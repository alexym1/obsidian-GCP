---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[DevOps et CI-CD]]"
modele: Serverless
doc: "https://cloud.google.com/build/docs"
aliases: ["Cloud Build"]
verifie: 2026-11
---
## En bref
Service d'intégration continue serverless : exécute des étapes de build (conteneurs) décrites dans un fichier `cloudbuild.yaml`, déclenchées à la main ou par un push Git.

## Cas d'usage
- Construire et publier une image Docker dans Artifact Registry
- Enchaîner tests, build et déploiement Cloud Run

## Exemple
```bash
gcloud builds submit --tag europe-west1-docker.pkg.dev/<project_id>/<repository>/mon-api:0.1.0 .
```

## Points d'attention
- Le compte de service de Cloud Build doit avoir les droits sur les ressources qu'il déploie
- Beaucoup d'équipes préfèrent GitHub Actions avec Workload Identity Federation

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
- Documentation : https://cloud.google.com/build/docs
