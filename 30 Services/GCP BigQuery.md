---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Data et analytics]]"
modele: Serverless
doc: "https://cloud.google.com/bigquery/docs"
aliases: ["BigQuery"]
verifie: 2026-11
---
## En bref
Entrepôt de données serverless : on interroge des téraoctets en SQL sans gérer de serveur, le stockage et le calcul étant séparés. BigQuery sait aussi lire des fichiers dans Cloud Storage (tables externes) et entraîner des modèles simples en SQL (BigQuery ML).

## Cas d'usage
- Centraliser les données d'analyse et les exposer aux outils de BI
- Préparer des jeux de données d'entraînement en SQL
- Analyser des logs exportés depuis Cloud Logging

## Exemple
```bash
bq query --use_legacy_sql=false \
  'SELECT categorie, COUNT(*) AS n
   FROM `<project_id>.<dataset>.ventes`
   GROUP BY categorie'
```

## Points d'attention
- En mode à la demande, on paie le volume scanné : sélectionner les colonnes utiles et partitionner les tables
- Prévisualiser le coût avec `--dry_run` avant une grosse requête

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
- Documentation : https://cloud.google.com/bigquery/docs
