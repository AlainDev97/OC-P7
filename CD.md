# Orion CRM — Livraison continue (CD)

## 1. Objectifs

Le pipeline de livraison continue permet d'automatiser la construction,
la validation et la publication des images Docker de l'application
Orion CRM dans GitHub Container Registry (GHCR).

GHCR a été retenu pour son intégration native à GitHub Actions,
la simplicité de son authentification et la traçabilité des versions.

Cette stratégie ne nécessite pas d'infrastructure d'hébergement
supplémentaire et correspond au périmètre retenu pour le projet.

## 2. Fonctionnement du pipeline

Le pipeline est défini dans `.github/workflows/ci.yml`.

Il repose sur trois jobs :

- `quality` : contrôles du client et du serveur via une matrice.
- `sonar` : analyse de la qualité et de la sécurité du code.
- `publish` : construction, validation et publication des images Docker.

Le job `publish` dépend des jobs `quality` et `sonar`.

La publication est uniquement déclenchée lors d'un push sur main,
si tous les contrôles précédents réussissent.

## 3. Déclencheurs

| Événement                  | CI  | Publication GHCR                  |
| -------------------------- | --- | --------------------------------- |
| Push sur main              | Oui | Oui, si les contrôles réussissent |
| Push sur une autre branche | Oui | Non                               |
| Pull request vers main     | Oui | Non                               |
| Exécution hebdomadaire     | Oui | Non                               |
| Exécution manuelle         | Oui | Non                               |

Les exécutions déjà engagées sur main ne sont pas automatiquement
annulées lors d'un nouveau push, afin de limiter les interruptions
pendant la publication.

## 4. Commandes d'intégration continue

| Commande                         | Objectif                                                      | Définition                    | Exécution                                 |
| -------------------------------- | ------------------------------------------------------------- | ----------------------------- | ----------------------------------------- |
| `npm ci`                         | Installer les dépendances verrouillées                        | ci.yml / package-lock.json    | CI et builds Docker                       |
| `npm run lint`                   | Vérifier les règles ESLint                                    | client et server/package.json | CI ou local                               |
| `npm run typecheck`              | Vérifier le typage TypeScript du front                        | client/package.json           | CI ou local                               |
| `npm run prisma:generate`        | Générer le client Prisma                                      | server/package.json           | CI, Docker ou local                       |
| `npm run build` (client)         | Construire le front avec Vite                                 | client/package.json           | CI, Docker ou local                       |
| `npm run build` (server)         | Compiler le back-end avec TypeScript                          | server/package.json           | CI, Docker ou local                       |
| `npm run test:coverage -- --run` | Exécuter Vitest sans mode interactif et générer la couverture | client et server/package.json | CI ou local                               |
| `npm audit --audit-level=high`   | Détecter les vulnérabilités des dépendances                   | ci.yml                        | PR, main, exécution planifiée ou manuelle |

Les rapports de couverture sont archivés dans GitHub Actions
et transmis à SonarQube Cloud.

La Quality Gate doit réussir avant la publication.

## 5. Commandes de livraison continue

Les commandes suivantes sont définies dans le job `publish`
du workflow `.github/workflows/ci.yml`.

| Commande                                                                 | Objectif                                                                         | Moment d'exécution        |
| ------------------------------------------------------------------------ | -------------------------------------------------------------------------------- | ------------------------- |
| `docker build --pull`                                                    | Construire les images à partir des Dockerfiles en actualisant les images de base | Après validation de la CI |
| `docker compose up -d --no-build --pull never --wait --wait-timeout 120` | Démarrer les images construites et attendre la disponibilité des services        | Avant publication         |
| `curl`                                                                   | Vérifier l'accessibilité du front et de l'API                                    | Smoke tests               |
| `docker compose ps -a`                                                   | Afficher l'état des conteneurs                                                   | Après les smoke tests     |
| `docker login`                                                           | Authentifier le runner auprès de GHCR                                            | Avant publication         |
| `docker tag`                                                             | Identifier les images par le SHA du commit                                       | Publication               |
| `docker push`                                                            | Transférer les images vers GHCR                                                  | Publication               |
| `docker compose logs --no-color`                                         | Afficher les logs pour diagnostiquer une erreur                                  | En cas d'échec            |
| `docker compose down -v`                                                 | Supprimer les conteneurs et la base SQLite temporaire                            | Nettoyage du runner       |
| `docker logout`                                                          | Fermer la session GHCR                                                           | Nettoyage du runner       |

## 6. Validation des conteneurs

Docker Compose orchestre les trois services :

1. migrate : applique les migrations Prisma.
2. server : démarre l'API Express.
3. client : démarre Nginx et sert l'application React.

La commande `prisma migrate deploy` est définie dans le service
migrate du fichier docker-compose.yml et exécutée au démarrage.

Les smoke tests vérifient les endpoints suivants :

- http://127.0.0.1:4200/
- http://127.0.0.1:4200/api/health

Les healthchecks permettent d'éviter l'exécution prématurée
des tests pendant le démarrage des services.

## 7. Versionnement des images

Les images sont publiées dans GHCR :

- ghcr.io/alaindev97/oc-p7-client
- ghcr.io/alaindev97/oc-p7-server

Chaque image est identifiée par le SHA complet du commit Git.

Les labels OCI permettent de renseigner la provenance du code
et la révision Git utilisée pour la construction.

Le digest SHA-256 permet d'identifier précisément une image,
indépendamment des modifications éventuelles de ses tags.

## 8. Sécurité

Les mesures suivantes sont appliquées :

- Utilisation du GITHUB_TOKEN fourni par GitHub Actions.
- Permission packages: write limitée au job publish.
- Permission contents: read pour la lecture du dépôt.
- Transmission du jeton à Docker via --password-stdin.
- Absence de secrets dans les Dockerfiles et les images.
- Exécution des contrôles CI avant publication.
- Blocage de la publication si les smoke tests échouent.

La base SQLite utilisée pendant la CI est temporaire
et ne contient aucune donnée de production.

La suppression du volume avec `docker compose down -v`
est réservée à cet environnement temporaire.

## 9. Gestion des erreurs

Lors de la première exécution du pipeline CD,
un smoke test a échoué avec l'erreur curl 56
(Connection reset by peer).

Les logs ont montré que le test avait été exécuté
immédiatement après le démarrage du conteneur Nginx.

La correction a consisté à :

- Attendre les healthchecks avec l'option --wait.
- Définir un délai maximal avec --wait-timeout.
- Autoriser des tentatives HTTP supplémentaires
  avec --retry-all-errors.

La publication a été automatiquement bloquée pendant
l'exécution ayant échoué.

Après correction, l'ensemble du pipeline a réussi.

## 10. Résultats obtenus

Validation effectuée le 2 janvier 2027 :

- CI front-end : succès.
- CI back-end : succès.
- SonarQube Cloud : succès.
- Construction Docker : succès.
- Migrations et healthchecks : succès.
- Smoke tests : succès.
- Publication des deux images GHCR : succès.

Durée du job CD : 1 minute et 7 secondes.

Exécution GitHub Actions :
https://github.com/AlainDev97/OC-P7/actions/runs/53227694924

## 11. Limites

La stratégie mise en œuvre automatise la livraison des images,
mais ne déploie pas l'application sur un serveur distant.

Les smoke tests contrôlent la disponibilité des services,
mais ne remplacent pas des tests fonctionnels complets.

Les analyses Docker Scout réalisées précédemment sont manuelles.
Des vulnérabilités système résiduelles restent documentées
dans DOCKER.MD.

L'application reste destinée à un environnement de démonstration.

## 12. Références

- https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images
- https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry
- https://docs.docker.com/reference/cli/docker/compose/up/
