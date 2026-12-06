---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[DevOps et CI-CD]]"
modele: PaaS
doc: "https://cloud.google.com/artifact-registry/docs"
aliases: ["Artifact Registry", "GAR"]
verifie: 2026-11
---
## En bref
Registre privé d'artefacts : images Docker, packages Python, npm, Maven, etc., stockés dans des dépôts régionaux avec des droits IAM. Il remplace Container Registry (gcr.io).

## Cas d'usage
- Publier les images Docker des APIs avant déploiement sur Cloud Run ou GKE
- Héberger des packages Python internes installables avec pip ou Poetry

## Exemple
```bash
gcloud auth configure-docker europe-west1-docker.pkg.dev
docker tag mon-api:0.1.0 europe-west1-docker.pkg.dev/<project_id>/<repository>/mon-api:0.1.0
docker push europe-west1-docker.pkg.dev/<project_id>/<repository>/mon-api:0.1.0
```

## Points d'attention
- Un dépôt a un format (Docker, Python…) fixé à la création
- Utiliser un compte de service avec les rôles `artifactregistry.reader` / `writer` plutôt qu'un compte personnel

## Procédures liées
```base
filters:
  and:
    - 'type == "procedure"'
    - services.contains(this)
    - not:
        - file.inFolder("90 Templates")
views:
  - type: table
    name: Procédures
    order:
      - file.name
      - verifie
```

## Liens
- Fournisseur : [[Google Cloud Platform]]
- Catégorie : [[DevOps et CI-CD]]
- Documentation : https://cloud.google.com/artifact-registry/docs
