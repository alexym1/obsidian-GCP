---
type: procedure
fournisseur: "[[Google Cloud Platform]]"
services: ["[[GCP IAM et comptes de service]]"]
source: Cloud providers services/GCP/Service Account
verifie: 2026-11
---
## Objectif
Travailler depuis un poste (ou une VM hors GCP) avec les droits d'un compte de service, sans télécharger de clé JSON : on « emprunte » son identité à partir de son propre compte.

## Prérequis
- Rôle `roles/iam.serviceAccountTokenCreator` sur le compte de service, accordé à son propre compte utilisateur.

## Utiliser le compte de service
```bash
gcloud config set project <project_id>
gcloud config set auth/impersonate_service_account <sa>@<project_id>.iam.gserviceaccount.com
gcloud auth application-default login \
  --impersonate-service-account=<sa>@<project_id>.iam.gserviceaccount.com
```
Les Application Default Credentials (ADC), utilisées par les SDK Python, sont écrites dans `~/.config/gcloud/application_default_credentials.json`.

## Revenir à son compte personnel
```bash
gcloud config set project <project_id>
gcloud config unset auth/impersonate_service_account
gcloud auth application-default login
```

## Dans un conteneur Docker local
Créer un conteneur qui porte la configuration gcloud, puis le monter dans le conteneur applicatif :
```bash
docker run -ti --name gcloud-config gcr.io/google.com/cloudsdktool/google-cloud-cli \
  gcloud auth login --update-adc
docker run -dti --volumes-from gcloud-config \
  -e GCLOUD_PROJECT=<project_id> -p 8000:8000 mon-api:0.1.0
```

## Vérifier
```bash
gcloud config list
gcloud auth application-default print-access-token > /dev/null && echo OK
```

Voir [[Comptes de service et identités applicatives]].

## Liens
- [[Google Cloud Platform]]
- [[GCP IAM et comptes de service]]
