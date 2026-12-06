---
type: procedure
fournisseur: "[[Google Cloud Platform]]"
services: ["[[GCP Artifact Registry]]", "[[GCP IAM et comptes de service]]"]
source: Cloud providers services/GCP/Artifact registry
verifie: 2026-11
---
## Objectif
Installer des packages Python privés hébergés dans un dépôt Python d'Artifact Registry, avec pip, Poetry ou pendant un build Docker.

## Prérequis
- Rôle `roles/artifactregistry.reader` sur le dépôt (idéalement porté par un compte de service, voir [[S'authentifier sur GCP par impersonation d'un compte de service]]).
- Identifiants locaux configurés : `gcloud auth application-default login`.

## Avec pip
Installer le plugin d'authentification, qui récupère un jeton à partir des identifiants gcloud :
```bash
pip install keyring keyrings.google-artifactregistry-auth
```
Déclarer le dépôt dans `pip.conf` (`~/.config/pip/pip.conf` sous Linux) :
```ini
[global]
extra-index-url = https://europe-west1-python.pkg.dev/<project_id>/<repository>/simple/
```

## Avec Poetry
```bash
poetry self add keyrings.google-artifactregistry-auth
```
Dans `pyproject.toml` :
```toml
[[tool.poetry.source]]
name = "<nom_source>"
url = "https://europe-west1-python.pkg.dev/<project_id>/<repository>/simple/"
priority = "explicit"
```

## Pendant un build Docker
Passer un jeton d'accès temporaire en argument de build plutôt que des identifiants :
```bash
REGISTRY=europe-west1-python.pkg.dev/<project_id>/<repository>/simple
docker build -t mon-image:0.1.0 \
  --build-arg AUTHED_PRIVATE=https://oauth2accesstoken:$(gcloud auth print-access-token)@$REGISTRY \
  .
```
Dans le `Dockerfile` :
```dockerfile
ARG AUTHED_PRIVATE=""
RUN if [ -n "$AUTHED_PRIVATE" ]; then \
      pip install --extra-index-url "$AUTHED_PRIVATE" -r requirements.txt; \
    else \
      pip install keyring keyrings.google-artifactregistry-auth && \
      pip install --no-cache-dir -r requirements.txt; \
    fi
```
Le jeton est valable environ une heure ; il reste visible dans l'historique de l'image. Pour une image publiée, préférer les secrets de build (`--secret`) de BuildKit.

## En cas de problème
- Erreur 403 : vérifier le rôle sur le dépôt et le projet actif (`gcloud config list`).
- Package introuvable : vérifier que l'URL se termine par `/simple/`.

## Liens
- [[Google Cloud Platform]]
- [[GCP Artifact Registry]]
- [[GCP IAM et comptes de service]]
