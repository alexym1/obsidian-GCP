---
type: procedure
fournisseur: "[[Google Cloud Platform]]"
services: ["[[GCP Artifact Registry]]"]
source: Cloud providers services/GCP/Artifact registry
verifie: 2026-11
---
## Objectif
Publier un package Python construit localement (`dist/*.whl`, `dist/*.tar.gz`) dans un dépôt Python d'Artifact Registry.

## Prérequis
- Un dépôt Artifact Registry au format Python.
- Rôle `roles/artifactregistry.writer` sur le dépôt, idéalement via un compte de service.
- Package construit : `python -m build` (ou `poetry build`).

## Étapes
1. Installer les outils :
```bash
pip install twine keyring keyrings.google-artifactregistry-auth
```
2. S'authentifier :
```bash
# Depuis Cloud Shell
gcloud auth login
# Depuis un poste ou une CI
gcloud auth application-default login
```
3. Publier :
```bash
PROJECT=<project_id>
REPOSITORY=<repository>
LOCATION=europe-west1
python -m twine upload --verbose \
  --repository-url https://$LOCATION-python.pkg.dev/$PROJECT/$REPOSITORY/ dist/*
```
Variante : déclarer le dépôt dans `~/.pypirc` puis `twine upload -r <repository> dist/*` :
```ini
[distutils]
index-servers =
    <repository>

[<repository>]
repository: https://europe-west1-python.pkg.dev/<project_id>/<repository>/
```

## Vérifier
```bash
gcloud artifacts files list --project=$PROJECT --repository=$REPOSITORY --location=$LOCATION
```

## En cas de problème
- Version déjà existante : Artifact Registry refuse d'écraser un fichier ; incrémenter la version.

## Liens
- [[Google Cloud Platform]]
- [[GCP Artifact Registry]]
