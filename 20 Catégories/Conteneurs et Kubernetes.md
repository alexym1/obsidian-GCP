---
type: categorie
aliases: []
---
## En bref
Exécuter des images Docker : soit en serverless (le fournisseur gère tout et facture à l'usage), soit sur un cluster Kubernetes managé.

## Services par besoin
| Besoin | Google Cloud Platform |
|---|---|
| Conteneurs serverless | [[GCP Cloud Run]] |
| Kubernetes managé | [[GCP Google Kubernetes Engine]] |
| Registre d'images | [[GCP Artifact Registry]] |

Les services en lien ont leur propre note ; les autres sont cités pour situer l'offre.

## Comment choisir
- Commencer par le serverless pour une API ou un job isolé
- Passer à Kubernetes quand plusieurs services partagent une plateforme, ou pour des besoins réseau / GPU avancés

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
- Concept : [[Architecture de Kubernetes]]
