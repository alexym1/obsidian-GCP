---
type: categorie
aliases: ["Gouvernance", "FinOps"]
---
## En bref
Organiser les ressources, suivre et maîtriser les coûts, gérer les quotas et appliquer des règles communes.

## Services par besoin
| Besoin | Google Cloud Platform |
|---|---|
| Hiérarchie | Organisation → dossiers → projets |
| Suivi des coûts et budgets | Cloud Billing (rapports, budgets) |
| Estimation | Google Cloud Pricing Calculator |
| Quotas | Par projet et par région |
| Étiquetage | Labels |

Les services en lien ont leur propre note ; les autres sont cités pour situer l'offre.

## Comment choisir
- Un projet par environnement (dev, prod) facilite droits et suivi des coûts
- Poser des budgets avec alertes dès le premier jour
- Étiqueter les ressources (projet, équipe, environnement)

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
