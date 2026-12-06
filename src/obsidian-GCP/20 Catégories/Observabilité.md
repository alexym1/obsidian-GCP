---
type: categorie
aliases: []
---
## En bref
Comprendre ce qui se passe en production : journaux, métriques, traces, tableaux de bord et alertes.

## Services par besoin
| Besoin | Google Cloud Platform |
|---|---|
| Suite complète | [[GCP Cloud Observability]] |
| Journaux et métriques | [[GCP Cloud Logging et Monitoring]] |
| Suivi applicatif (APM) | Cloud Trace, Cloud Profiler, Error Reporting (dans [[GCP Cloud Observability]]) |

Les services en lien ont leur propre note ; les autres sont cités pour situer l'offre.

## Comment choisir
- Journaux structurés (JSON) pour pouvoir filtrer
- Surveiller le volume ingéré : c'est lui qui coûte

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
