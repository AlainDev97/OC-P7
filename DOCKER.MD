- [Docker and containerization](DOCKER.md)

# Orion CRM — Conteneurisation Docker

## 1. Objectifs

La conteneurisation permet de standardiser les environnements d'exécution, de simplifier le démarrage de l'application et de préparer son déploiement continu.

## 2. Architecture

L'application est orchestrée par Docker Compose et repose sur trois services :

| Service | Technologie                | Rôle                                          |
| ------- | -------------------------- | --------------------------------------------- |
| client  | Nginx / React              | Interface utilisateur et reverse proxy        |
| server  | Node.js / Express / Prisma | API REST                                      |
| migrate | Prisma CLI                 | Initialisation et migration de la base SQLite |

Les services communiquent sur un réseau Docker dédié. Seul le front-end est accessible depuis la machine hôte.

## 3. Choix des images

| Composant             | Image officielle      |
| --------------------- | --------------------- |
| Compilation front-end | node:22-bookworm-slim |
| Production front-end  | nginx:stable-alpine   |
| Compilation back-end  | node:22-bookworm-slim |
| Production back-end   | node:22-bookworm-slim |

Les variantes Slim et Alpine réduisent le nombre de composants nécessaires.

Debian Bookworm Slim a été retenue pour le back-end afin de garantir la compatibilité observée avec Prisma 5 et OpenSSL.

Une alternative Debian Trixie Slim a été analysée. Elle présentait toujours les mêmes CVE critiques liées à Perl. Bookworm a donc été conservée pour préserver l'environnement fonctionnel validé.

## 4. Optimisation des Dockerfiles

Les Dockerfiles utilisent une construction multi-stage permettant de séparer la compilation de l'environnement de production.

### Front-end

- Installation reproductible avec npm ci.
- Compilation React avec Vite.
- Service des fichiers statiques avec Nginx.
- Gestion du routage SPA.
- Reverse proxy des requêtes API.
- Désactivation des source maps de production.
- Mise à jour des packages Alpine.

### Back-end

- Installation reproductible avec npm ci.
- Génération du client Prisma.
- Compilation TypeScript.
- Suppression des dépendances de développement.
- Suppression de npm et npx dans l'environnement final.
- Exécution directe de Node.js.

La CLI Prisma est conservée pour permettre les migrations depuis le service dédié.

## 5. Orchestration Docker Compose

Docker Compose automatise l'ordre de démarrage :

1. Application des migrations Prisma.
2. Démarrage du serveur Express.
3. Vérification du healthcheck du serveur.
4. Démarrage du client Nginx.
5. Vérification du healthcheck du client.

Les services client et serveur utilisent des contrôles de santé HTTP.

## 6. Persistance des données

La base SQLite est stockée dans un volume Docker nommé orion-data, monté dans /app/data.

Les données sont ainsi indépendantes du cycle de vie des conteneurs.

La persistance des données après redémarrage de Docker a été vérifiée.

## 7. Sécurisation des images

Les mesures suivantes sont mises en œuvre :

- Utilisation d'images officielles et minimales.
- Exécution des services avec des utilisateurs non-root.
- Exclusion des fichiers sensibles et des bases locales via .dockerignore.
- Réduction des dépendances présentes dans les images finales.
- Suppression des outils inutiles à l'exécution.
- Limitation de l'exposition réseau.
- Analyse des images avec Docker Scout.
- Mise à jour des packages système Alpine.

## 8. Résultats des analyses Docker Scout

Les analyses du 1er janvier 2027 portent sur les vulnérabilités de sévérité critique et élevée.

| Indicateur        | Avant correction | Après correction |
| ----------------- | ---------------: | ---------------: |
| Alertes front-end |               14 |               13 |
| Alertes back-end  |               49 |               12 |
| Alertes critiques |                4 |                2 |
| Alertes élevées   |               59 |               23 |
| Total             |               63 |               25 |

Les corrections ont permis une réduction de 60,3 % des alertes analysées, notamment grâce à la suppression de npm dans l'image de production du serveur.

### Vulnérabilités résiduelles

Certaines vulnérabilités système ne disposent pas de correctif selon Docker Scout pour les versions analysées.

Une veille régulière, la reconstruction des images et de nouvelles analyses seront nécessaires.

Les images ne sont pas considérées comme exemptes de vulnérabilités. L'application reste destinée à un environnement de démonstration local. Toute exposition publique nécessite une évaluation complémentaire des risques et des contrôles d'accès.

## 9. Démarrage de l'application

Depuis la racine du projet :

```bash
docker compose up -d --build
```

L'application est accessible sur http://localhost:4200.

Le healthcheck de l'API est accessible sur http://localhost:4200/api/health.

### Vérification des conteneurs

```bash
docker compose ps -a
```

Résultats attendus :

- Client : Healthy.
- Serveur : Healthy.
- Migration : Exited (0).

### Arrêt de l'application

```bash
docker compose down
```

L'option -v ne doit pas être utilisée si les données SQLite doivent être conservées.

### Reconstruction avec actualisation des images de base

```bash
docker compose build --pull --no-cache
```

### Analyse des vulnérabilités

```bash
docker scout cves --only-severity critical,high local://orion-crm-client:local

docker scout cves --only-severity critical,high local://orion-crm-server:local
```

## 10. Références techniques

- Docker Best Practices : https://docs.docker.com/build/building/best-practices/
- Docker Compose : https://docs.docker.com/compose/
- Docker Scout : https://docs.docker.com/scout/
- Images officielles Node.js : https://hub.docker.com/_/node
- Images officielles Nginx : https://hub.docker.com/_/nginx

Cette conteneurisation constitue la base technique de la future chaîne de déploiement continu.
