---
type: categorie
aliases: []
---
## En bref
Collecter, transformer, stocker et analyser des données : entrepôts de données, moteurs de traitement batch ou flux, messagerie et orchestrateurs de pipelines.

## Services par besoin
| Besoin | Google Cloud Platform |
|---|---|
| Entrepôt de données | [[GCP BigQuery]] |
| Traitement batch / flux | [[GCP Dataflow]] ; Dataproc (Spark) |
| Messagerie / événements | [[GCP Pub-Sub]] |
| Orchestration de pipelines | [[GCP Cloud Composer]] |

Les services en lien ont leur propre note ; les autres sont cités pour situer l'offre.

## Comment choisir
- Entrepôt serverless si les volumes sont variables, capacité réservée s'ils sont stables
- Messagerie pour découpler producteurs et consommateurs
- Orchestrateur dès qu'un pipeline a des étapes dépendantes et des reprises

## Services de la catégorie
```base
filters:
  and:
    - 'type == "service"'
    - categorie == this
    - not:
        - file.inFolder("90 Templates")
views:
  - type: table
    name: Services
    groupBy:
      property: fournisseur
      direction: ASC
    order:
      - file.name
      - modele
```

## Liens
- [[00 Accueil]]
