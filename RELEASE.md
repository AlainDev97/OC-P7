# Orion CRM — Versionnement et releases

## 1. Politique de versionnement

Le projet utilise Semantic Versioning (SemVer) selon
le format MAJOR.MINOR.PATCH.

| Type  | Objectif                           | Exemple       |
| ----- | ---------------------------------- | ------------- |
| MAJOR | Modification incompatible          | 1.0.0 → 2.0.0 |
| MINOR | Nouvelle fonctionnalité compatible | 1.0.0 → 1.1.0 |
| PATCH | Correction compatible              | 1.0.0 → 1.0.1 |

Les pré-releases utilisent le suffixe `-rc.N`,
par exemple `v1.0.0-rc.1`.

## 2. Stratégie de publication

- Une release n'est pas créée à chaque commit.
- Le développeur décide manuellement du moment de publication
  en créant un tag Git.
- Aucune branche spécifique aux releases n'est nécessaire.
- Une release candidate peut être créée avant une version stable.
- La création de la release et de ses notes est automatisée.
- La version est définie par le tag, sans utiliser semantic-release.

Cette approche limite la complexité tout en garantissant
la traçabilité des versions publiées.

## 3. Workflow automatisé

Le workflow `.github/workflows/release.yml` est déclenché
lorsqu'un tag commençant par `v` est poussé sur GitHub.

Il réalise les opérations suivantes :

1. Validation du format du tag SemVer.
2. Recherche d'une CI réussie sur main pour le même commit.
3. Récupération des artefacts de compilation.
4. Création des archives ZIP client et serveur.
5. Publication de la release GitHub.
6. Génération automatique des notes de version.

Les artefacts CI sont conservés pendant 14 jours.
Le tag doit donc référencer un commit disposant encore
d'artefacts issus d'une CI réussie.

## 4. Commandes de publication

Création d'une release candidate :

```bash
git tag -a v1.0.0-rc.1 -m "First release candidate"
git push origin v1.0.0-rc.1
```

Publication de la version stable sur le même commit :

```bash
git tag -a v1.0.0 'v1.0.0-rc.1^{commit}' -m "First stable release"
git push origin v1.0.0
```

## 5. Sécurité

- Utilisation du GITHUB_TOKEN de GitHub Actions.
- Permission actions: read pour récupérer les artefacts.
- Permission contents: write pour créer les releases.
- Publication uniquement à partir d'une CI réussie.
- Exclusion des fichiers .env, bases de données locales
  et dossiers node_modules.

## 6. Lancement depuis les artefacts

Prérequis : Node.js 22 et npm.

Télécharger et décompresser les deux archives disponibles
depuis la section Releases de GitHub.

### Back-end (PowerShell)

```powershell
$env:DATABASE_URL = "file:./release-test.db"
$env:CLIENT_ORIGIN = "http://localhost:4200"
$env:PORT = "8080"

npm ci --omit=dev
npm run prisma:generate
npx prisma migrate deploy
npm run start
```

### Front-end

```powershell
npm ci
npm run preview -- --host localhost --port 4200 --strictPort
```

L'application est accessible sur http://localhost:4200.

Aucune reconstruction de l'application n'est nécessaire.
Vite Preview est réservé à la validation locale.

## 7. Résultats

Le 2 janvier 2027 :

- Pré-release v1.0.0-rc.1 : publiée avec succès.
- Test local de lancement depuis les archives : réussi.
- Release stable v1.0.0 : publiée avec succès.
- Publication des artefacts front-end et back-end : réussie.

La version stable reprend le même commit et les mêmes
builds CI que la pré-release validée.

## 8. Références

- https://semver.org/lang/fr/
- https://cli.github.com/manual/gh_release_create
- https://github.com/AlainDev97/OC-P7/releases
