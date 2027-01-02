# Orion CRM — Plans d'automatisation CI/CD

**P7 Lead Developer JavaScript — Étape 2**  
Date : 28 décembre 2026  
Statut : planification préalable à l'implémentation ; propositions à valider et à ajuster aux consignes suivantes.

## 1. Contexte et objectifs

Orion CRM est une application full-stack organisée en monorepo : `client/` (React, TypeScript, Vite) et `server/` (Node.js 22, Express 5, TypeScript, Prisma, SQLite). Chaque application dispose de son propre `package.json` et `package-lock.json`. Les builds et les deux tests de démonstration réussissent localement ; ces tests ne vérifient toutefois aucun comportement métier. Des Dockerfiles initiaux existent pour les deux applications.

L'objectif est de détecter les régressions et anomalies au plus tôt, garantir des builds reproductibles, fournir des preuves vérifiables et automatiser les livraisons sans déployer une version dont les contrôles ont échoué.

## 2. Plan de testing périodique

### 2.1 Types de tests et contrôles

| Périmètre  | Contrôle envisagé                                                                       | Objectif                                                                |
| ---------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Front-end  | Vitest + React Testing Library : composants, formulaires, validations et interactions   | Valider le comportement de l'interface et prévenir les régressions      |
| Front-end  | Tests des hooks/services avec API simulée                                               | Vérifier les états chargement, succès, erreur et les appels HTTP        |
| Back-end   | Vitest : services métier et validation des entrées                                      | Vérifier les règles de gestion, notamment les contacts et organisations |
| Back-end   | Tests d'intégration HTTP (Supertest envisagé) et Prisma sur SQLite isolée               | Valider les routes CRUD, codes HTTP, erreurs et persistance             |
| Full-stack | Tests E2E ciblés (Playwright envisagé) : organisation, contact, consultation et erreurs | Vérifier les principaux parcours de bout en bout                        |
| Front-end  | ESLint, `npm run typecheck`, `npm run build`                                            | Détecter erreurs statiques, incompatibilités et erreurs de compilation  |
| Back-end   | ESLint, génération Prisma et `npm run build`                                            | Vérifier le client ORM et la compilation TypeScript                     |

Les outils d'intégration et E2E sont des propositions : ils ne sont pas déclarés installés. Les tests de démonstration seront complétés par des assertions métier réelles. Préparer des données de test reproductibles, isolées de toute base de production ; chaque exécution doit repartir d'un état connu. Utiliser Node.js 22 LTS, npm et les deux lockfiles pour la reproductibilité.

### 2.2 Fréquence et événements de déclenchement

| Événement GitHub Actions                 | Contrôles                                                                                            | Objectif et conséquence                                                                                                          |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Push sur les branches de travail         | Installation propre, lint, typage, tests unitaires et d'intégration, couverture, build front et back | Retour rapide au développeur ; pas de publication ou déploiement                                                                 |
| Pull request vers main (ou mise à jour)  | Même socle + SonarQube Cloud, audit des dépendances et tests E2E ciblés                              | Valider la non-régression et la qualité avant fusion ; échec d'un contrôle requis = fusion bloquée                               |
| Push sur main après fusion               | Socle complet, SonarQube Cloud, audit, E2E et construction des images                                | Autoriser la publication puis le déploiement uniquement lorsque les contrôles requis sont satisfaits                             |
| Chaque lundi à 04 h 00 UTC (schedule)    | Suite complète, audit actualisé des dépendances et analyse de qualité sur la branche principale      | Détecter une régression ou une vulnérabilité apparue sans changement du code ; aucune publication automatique par ce déclencheur |
| Déclenchement manuel (workflow_dispatch) | Rejouer les contrôles à la demande                                                                   | Diagnostiquer un incident, valider une correction ; aucun déploiement implicite                                                  |

Les push sur une branche avec PR ouverte peuvent générer deux runs ; prévoir une stratégie de concurrence et d'annulation des exécutions obsolètes, sans annuler un déploiement déjà engagé. Les déclencheurs exacts seront ajustés aux futures consignes. Un scan Sonar nécessitant un secret est exécuté seulement dans un contexte de confiance : les PR venant de forks ne reçoivent pas les secrets et nécessitent une procédure de validation sûre avant fusion.

### 2.3 Ordre, résultats et critères

- Exécuter les vérifications client et serveur en jobs distincts et si possible parallèles. Installer avec `npm ci` dans chaque dossier et mettre en cache les téléchargements npm selon le lockfile correspondant.
- Pour le serveur, générer Prisma (`npm run prisma:generate`) et appliquer les migrations à une base de test distincte si les tests réels en ont besoin.
- Utiliser Vitest en mode non interactif : `npm test -- --run`. Configurer la couverture V8 et produire LCOV pour SonarQube Cloud ainsi que les rapports lisibles ; le package de couverture doit être compatible avec la version de Vitest.
- Exécuter lint, contrôle de types, tests et builds avant la construction / publication des images. Ne pas considérer une suite vide ou uniquement composée de tests factices comme suffisante.
- Critères proposés : tous les tests et builds réussissent, aucune erreur ESLint/TypeScript, aucune baisse non justifiée de la couverture, objectif progressif de 80 % de couverture du nouveau code, à ajuster après la mesure initiale. Un seuil global de 80 % n'est pas présenté comme une exigence OpenClassrooms ni imposé avant d'avoir établi la couverture de référence.
- Archiver les rapports de tests et couverture, logs utiles et résultats d'analyse avec le SHA du commit. Permettre l'examen des échecs (sans secrets).

## 3. Plan de sécurité

### 3.1 Analyse statique et qualité

SonarQube Cloud (anciennement SonarCloud) sera intégré au pipeline GitHub Actions. Un projet d'analyse couvrant `client/src` et `server/src` est privilégié pour cette petite application ; la configuration sera validée lors de son intégration. L'analyse aidera à identifier :

- vulnérabilités et problèmes de sécurité dans le code ;
- security hotspots nécessitant une revue humaine ;
- problèmes de fiabilité (bugs potentiels) ;
- problèmes de maintenabilité (code smells, complexité, duplication) ;
- couverture des tests importée depuis les rapports LCOV de Vitest.

N'enregistrer aucun rapport factice. Exclure les dépendances, sorties `dist/`, fichiers générés et rapports de couverture des sources analysées. Exécuter les tests avant l'analyse, agréger les deux rapports LCOV et définir la Quality Gate pour surveiller la qualité du nouveau code. Un échec ou une absence de résultat requis empêche la publication et le déploiement. Configurer un contrôle CI requis sur main pour vérifier effectivement cette condition, si les paramètres GitHub et Sonar le permettent. Les seuils exacts de la Quality Gate seront consignés après configuration (pas d'affirmation qu'elle est déjà opérationnelle).

### 3.2 Dépendances et secrets

| Risque                                | Mesure proposée                                                                                                                                                                                                                                       |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Dépendances npm vulnérables           | `npm audit` sur client et serveur, contrôle sur PR/main et hebdomadaire ; bloquer la livraison pour une vulnérabilité haute ou critique non acceptée, distinguer dépendances de production et de développement, documenter toute exception temporaire |
| Mise à jour incompatible              | Dependabot ou revue périodique, mises à jour ciblées par PR ; valider avec les tests ; éviter les migrations majeures forcées                                                                                                                         |
| Fuite de secrets                      | GitHub Actions Secrets ou secrets de l'environnement cible ; `SONAR_TOKEN`, éventuels identifiants de déploiement ; ne jamais commiter ni afficher les valeurs                                                                                        |
| Accès excessif à GitHub               | Permissions minimales (`contents: read` pour CI, `packages: write` pour la publication uniquement), credentials limités au job qui en a besoin                                                                                                        |
| Actions ou images tierces compromises | Provenance officielle, versions maintenues, épingler les actions à un SHA complet vérifié et les images de production à un digest ; contrôler les mises à jour                                                                                        |
| Fuite en build front-end              | Les variables `VITE_*` sont publiques une fois intégrées au bundle ; n'y mettre aucun secret                                                                                                                                                          |
| Exposition de l'API                   | Accès limité à l'environnement de démonstration tant que l'authentification et les contrôles d'accès ne sont pas évalués ; aucun jeu de données personnel réel                                                                                        |

SonarQube Cloud est complémentaire à l'audit des dépendances et ne garantit pas l'absence de vulnérabilités. Une analyse des images (scanner adapté, par exemple Trivy) est envisageable avant publication, à confirmer selon les consignes suivantes.

## 4. Plan de conteneurisation et déploiement

### 4.1 Rôle des Dockerfiles

- `client/Dockerfile` : construire l'application Vite puis servir les fichiers statiques de `dist/` par Nginx (avec fallback SPA pour React Router). Ne pas utiliser `vite preview` comme serveur de production.
- `server/Dockerfile` : compiler TypeScript, générer Prisma et exécuter `node dist/index.js` dans une image de runtime. Préférer une base Node 22 slim compatible avec Prisma et les bibliothèques nécessaires ; vérifier la compatibilité avant de choisir Alpine.
- Optimiser les deux Dockerfiles existants : multi-stage, couches de cache, `npm ci`, dépendances de runtime uniquement dans l'image finale, `.dockerignore`, utilisateur sans privilèges lorsque possible, absence de secrets et fichiers inutiles dans les images.
- Garder le client et le serveur indépendants, avec des images distinctes construites à partir du même commit.

### 4.2 Rôle de Docker Compose

Un fichier Compose à la racine doit décrire les services client et serveur, leurs images, réseau interne, configuration et healthchecks. Le serveur doit être accessible au reverse proxy Nginx via son nom de service ; le navigateur utilisera une URL API relative (`/api`) pour éviter les problèmes de DNS de conteneurs et permettre la configuration par environnement.

- Publier uniquement les ports nécessaires ; le back-end peut rester sur le réseau interne.
- Healthcheck HTTP du serveur sur `/api/health` et contrôle de l'interface ; vérifier la disponibilité avant de considérer le déploiement réussi.
- Conserver le fichier SQLite dans un volume persistant, monté sur un emplacement explicitement configuré via `DATABASE_URL`. Éviter la perte des données lorsque le conteneur est remplacé.
- Exécuter les migrations de production avec `prisma migrate deploy` avant mise en service, dans une étape dédiée disposant des droits nécessaires ; effectuer une sauvegarde cohérente au préalable.
- Démarrage local / démonstration : `docker compose up -d` ; contrôle : `docker compose ps`, logs et smoke tests HTTP.

### 4.3 Publication et déploiement envisagés

> Actualisation du 2 janvier 2027 :
> la stratégie retenue pour l'étape 5 est la publication
> automatisée des images Docker dans GHCR, après validation
> de la CI et des smoke tests.
> Aucun déploiement sur un serveur distant n'est réalisé.
> Les contrôles et les limites sont documentés dans CD.md.

1. Un push ou une PR déclenche les contrôles d'intégration continue ; aucun secret de déploiement dans les jobs de validation.
2. Sur un push validé sur main, construire les deux images de production, exécuter les contrôles d'image retenus, puis publier dans GitHub Container Registry (GHCR) avec des tags immuables par SHA de commit et, si nécessaire, une version de release ; capturer les digests. Ne pas dépendre uniquement de `latest`.
3. Déployer automatiquement la paire d'images validée sur un environnement de démonstration/staging, via Docker Compose sur un hôte Docker dédié. L'hôte devra être identifié et autorisé ; aucun hébergement distant n'est supposé déjà disponible. En attendant, démontrer le démarrage et les smoke tests sur un environnement Docker éphémère, sans prétendre qu'il s'agit d'une production persistante.
4. Mettre à jour la configuration vers les images validées, sauvegarder les données, télécharger les images et effectuer les migrations nécessaires. Démarrer les services, vérifier leur santé et exécuter un parcours de test minimal.
5. Pour une production réelle, prévoir environnement GitHub protégé et validation appropriée à l'exposition ; publication des images ≠ déploiement. Ne pas exposer de CRM sans contrôles d'accès adaptés.
6. Journaliser l'identifiant de version, les résultats des contrôles et les événements de livraison. Ne pas lancer deux déploiements simultanés sur le même environnement.

### 4.4 Risques et reprise

| Échec                                                | Réaction prévue                                                                                                                             |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Tests, build, audit ou Quality Gate                  | Arrêter la chaîne ; ne pas publier/déployer la version                                                                                      |
| Échec au téléchargement/démarrage                    | Conserver ou relancer la paire d'images précédente connue comme stable                                                                      |
| Migration SQLite incompatible ou déploiement dégradé | Arrêter la mise en service, restaurer une sauvegarde cohérente si le schéma l'exige, relancer la version compatible et vérifier les données |
| Perte de connectivité ou panne de l'hôte             | Conserver les preuves, diagnostiquer et relancer explicitement après résolution                                                             |

La procédure de sauvegarde, restauration et mise à jour sera approfondie dans le livrable dédié des étapes ultérieures. Toute modification du pipeline sera validée par la même CI et les plans seront mis à jour en cas de changement.

## 5. Vérification et preuves attendues

| Critère                                 | Preuve future                                                                                   |
| --------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Déclenchements conformes                | Historique GitHub Actions (push, PR, schedule, exécution manuelle)                              |
| Tests réellement fonctionnels           | Code des suites, logs, résultats et couverture pour front et back                               |
| Qualité et sécurité intégrées           | Rapport SonarQube, Quality Gate, résultats audit et contrôles CI                                |
| Conteneurs reproductibles               | Dockerfiles, fichier Compose, logs de build et smoke tests                                      |
| Publication / déploiement conditionnels | Images GHCR identifiées par SHA/digest, logs de déploiement, healthchecks                       |
| Reprise                                 | Preuve d'un exercice de retour à une version stable et, séparément, de restauration des données |

À ce stade, seules les règles et intentions sont définies. Les preuves seront collectées au fil de l'implémentation puis résumées pour la soutenance.

## 6. Références techniques

- GitHub Actions, CI Node.js : https://docs.github.com/en/actions/tutorials/build-and-test-code/nodejs
- Workflow open source : https://github.com/actions/starter-workflows/blob/main/ci/node.js.yml
- GitHub Actions, environnements : https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments
- SonarQube Cloud et GitHub : https://docs.sonarsource.com/sonarqube-cloud/discovering-sonarcloud/integration-with-devops-platforms/github
- SonarQube Cloud, Quality Gates : https://docs.sonarsource.com/sonarqube-cloud/standards/quality-gates
- SonarQube Cloud, couverture JS/TS : https://docs.sonarsource.com/sonarqube-cloud/analyzing-source-code/test-coverage/javascript-typescript-test-coverage
- Docker, bonnes pratiques : https://docs.docker.com/build/building/best-practices/
- Vite, déploiement statique : https://vite.dev/guide/static-deploy

Consultation : 28 décembre 2026.
