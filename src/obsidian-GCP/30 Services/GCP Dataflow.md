---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Data et analytics]]"
modele: Serverless
doc: "https://cloud.google.com/dataflow/docs"
aliases: ["Dataflow"]
verifie: 2026-11
---
## En bref
Exécute des pipelines Apache Beam, en batch ou en flux, sur des workers que Google crée et dimensionne automatiquement.

## Cas d'usage
- Transformer des fichiers de Cloud Storage vers BigQuery
- Traitement temps réel de messages Pub/Sub
- Prétraitement massif de données avant entraînement

## Exemple
```bash
python pipeline.py \
  --runner=DataflowRunner \
  --project=<project_id> \
  --region=europe-west1 \
  --temp_location=gs://<bucket>/tmp
```

## Points d'attention
- Il faut écrire le pipeline avec Apache Beam ; pour du Spark existant, Dataproc est plus direct
- Surveiller l'autoscaling : un pipeline en flux tourne et coûte en continu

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
- Catégorie : [[Data et analytics]]
- Documentation : https://cloud.google.com/dataflow/docs
