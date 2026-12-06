---
type: categorie
aliases: []
---
## En bref
Services qui exécutent du code : des machines virtuelles où l'on gère tout, jusqu'aux fonctions et jobs serverless où l'on ne fournit que le code ou l'image.

## Services par besoin
| Besoin | Google Cloud Platform |
|---|---|
| Machines virtuelles | [[GCP Compute Engine]] |
| Machines GPU | GPU sur GCP Compute Engine, TPU |
| Fonctions serverless | [[GCP Cloud Run Functions]] |
| Jobs batch serverless | Cloud Run jobs (cf. GCP Cloud Run) |

Les services en lien ont leur propre note ; les autres sont cités pour situer l'offre.

## Comment choisir
- VM : besoin de contrôle complet, logiciel non conteneurisé ou GPU dédié
- Fonction : traitement court déclenché par un événement
- Job serverless : traitement batch conteneurisé, planifié ou ponctuel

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
