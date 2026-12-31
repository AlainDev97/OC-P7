# Orion CRM — Intégration continue (CI)

## 1. Objectifs

Le pipeline d'intégration continue automatise la validation du code front-end et back-end afin de détecter les régressions, les erreurs de compilation et les problèmes de sécurité avant le déploiement.

## 2. Technologies utilisées

| Outil           | Rôle                                    |
| --------------- | --------------------------------------- |
| GitHub Actions  | Orchestration du pipeline CI            |
| Node.js 22.22.2 | Environnement d'exécution               |
| npm             | Installation et audit des dépendances   |
| ESLint          | Analyse statique du code                |
| TypeScript      | Vérification du typage et compilation   |
| Vite 6.4.6      | Construction du front-end               |
| Vitest 5.1.2    | Exécution des tests                     |
| Coverage V8     | Mesure de la couverture des tests       |
| SonarQube Cloud | Analyse de la qualité et de la sécurité |

## 3. Déclenchement du pipeline

Le workflow est défini dans `.github/workflows/ci.yml`.

| Événement                       | Contrôles front/back | Audit npm | SonarQube |
| ------------------------------- | -------------------- | --------- | --------- |
| Push sur une branche de travail | Oui                  | Non       | Non       |
| Push sur main                   | Oui                  | Oui       | Oui       |
| Pull request interne vers main  | Oui                  | Oui       | Oui       |
| Pull request externe vers main  | Oui                  | Oui       | Non       |
| Chaque lundi à 04 h UTC         | Oui                  | Oui       | Oui       |
| Exécution manuelle              | Oui                  | Oui       | Sur main  |

Une stratégie de concurrence permet d'annuler les exécutions devenues obsolètes.

## 4. Organisation du pipeline

Les contrôles front-end et back-end sont exécutés en parallèle grâce à une stratégie matricielle GitHub Actions.

### Front-end

1. Installation des dépendances avec npm ci.
2. Analyse ESLint.
3. Vérification du typage TypeScript.
4. Construction de l'application avec Vite.
5. Exécution des tests Vitest avec couverture.
6. Publication du rapport de couverture.
7. Audit des dépendances selon le déclencheur.

### Back-end

1. Installation des dépendances avec npm ci.
2. Génération du client Prisma.
3. Analyse ESLint.
4. Compilation TypeScript.
5. Exécution des tests Vitest avec couverture.
6. Publication du rapport de couverture.
7. Audit des dépendances selon le déclencheur.

L'utilisation de npm ci et des fichiers package-lock.json garantit une installation reproductible des dépendances.

## 5. Analyse SonarQube Cloud

L'analyse SonarQube Cloud intervient après la réussite des deux jobs de validation.

Le fichier sonar-project.properties définit les sources analysées, les exclusions, les fichiers de tests et les rapports LCOV.

Les deux rapports de couverture sont récupérés depuis les artefacts GitHub Actions, conservés pendant 14 jours.

La Quality Gate permet de contrôler les critères de qualité configurés dans SonarQube Cloud. Son résultat est attendu par le pipeline. En cas d'échec de la Quality Gate, le job SonarQube échoue également.

## 6. Sécurité du pipeline

Les mesures suivantes sont mises en place :

- Stockage du SONAR_TOKEN dans les GitHub Actions Secrets.
- Absence de secrets en clair dans le workflow.
- Permissions GitHub limitées à contents: read.
- Actions GitHub épinglées à des SHA de commits.
- Audit npm bloquant pour les vulnérabilités hautes et critiques.
- Absence d'exposition du token Sonar aux pull requests externes.
- Mise à jour ciblée des dépendances vulnérables.
- Restriction des origines CORS autorisées.
- Désactivation de l'en-tête HTTP X-Powered-By.

## 7. Résultats obtenus

Les premières exécutions du pipeline ont validé les builds, les tests existants et l'analyse SonarQube Cloud.

| Indicateur                      | Avant correction | Après correction |
| ------------------------------- | ---------------- | ---------------- |
| Problèmes de sécurité SonarQube | 2                | 0                |
| Note de sécurité                | C                | A                |
| Note de fiabilité               | A                | A                |
| Note de maintenabilité          | A                | A                |
| Duplication du code             | 0 %              | 0 %              |
| Couverture des tests            | 0 %              | 0 %              |
| Quality Gate                    | Passed           | Passed           |

Les corrections de sécurité ont été validées lors du commit e890452d.

## 8. Limites et améliorations envisagées

Les tests initialement fournis sont des tests de démonstration et ne couvrent pas encore les fonctionnalités métier.

Les améliorations suivantes sont envisagées :

- Enrichissement des tests unitaires.
- Ajout de tests d'intégration et de tests end-to-end.
- Augmentation progressive de la couverture.
- Traitement des problèmes de fiabilité restants.
- Vérification des autres déclencheurs du pipeline.
- Configuration des contrôles obligatoires avant fusion sur main.
- Intégration de la CI avec la future chaîne de déploiement continu.

## 9. Liens utiles

- Dépôt : https://github.com/AlainDev97/OC-P7
- Exécutions CI : https://github.com/AlainDev97/OC-P7/actions
- SonarQube : https://sonarcloud.io/dashboard?id=AlainDev97_OC-P7
- Plans d'automatisation : PLAN-AUTOMATISATION.md
