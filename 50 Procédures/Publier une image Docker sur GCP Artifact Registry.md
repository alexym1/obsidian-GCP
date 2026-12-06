---
type: procedure
fournisseur: "[[Google Cloud Platform]]"
services: ["[[GCP Artifact Registry]]"]
source: Cloud providers services/GCP/Artifact registry
verifie: 2026-11
---
## Objectif
Construire une image Docker, la publier dans un dépôt Docker d'Artifact Registry et, au besoin, dans GitHub Container Registry.

## Prérequis
- Un dépôt Artifact Registry au format Docker.
- Rôle `roles/artifactregistry.writer`, idéalement via un compte de service.

## Étapes
1. Construire l'image :
```bash
IMAGE_NAME=mon-api
VERSION=0.1.0
docker build -t $IMAGE_NAME:$VERSION -f docker/Dockerfile --build-arg PKG_VERSION=$VERSION .
```
2. Configurer Docker pour Artifact Registry (une fois par poste) :
```bash
gcloud auth login
gcloud auth configure-docker europe-west1-docker.pkg.dev
```
3. Étiqueter et pousser :
```bash
ARTIFACT_REGISTRY=europe-west1-docker.pkg.dev/<project_id>/<repository>
docker tag $IMAGE_NAME:$VERSION $ARTIFACT_REGISTRY/$IMAGE_NAME:$VERSION
docker push $ARTIFACT_REGISTRY/$IMAGE_NAME:$VERSION
```

## Variante : GitHub Container Registry
```bash
echo "$CR_PAT" | docker login ghcr.io -u <utilisateur_github> --password-stdin
docker tag $IMAGE_NAME:$VERSION ghcr.io/<organisation>/<depot>/$IMAGE_NAME:$VERSION
docker push ghcr.io/<organisation>/<depot>/$IMAGE_NAME:$VERSION
```
`CR_PAT` est un jeton GitHub avec le droit `write:packages`, à garder hors des fichiers versionnés.

## Vérifier
```bash
gcloud artifacts docker images list europe-west1-docker.pkg.dev/<project_id>/<repository>
```

## Liens
- [[Google Cloud Platform]]
- [[GCP Artifact Registry]]
