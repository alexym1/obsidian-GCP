---
type: categorie
aliases: []
---
## En bref
Construire, publier et déployer : registres d'artefacts, pipelines d'intégration et de déploiement continus, infrastructure as code.

## Services par besoin
| Besoin | Google Cloud Platform |
|---|---|
| Registre d'images et de packages | [[GCP Artifact Registry]] |
| CI/CD | [[GCP Cloud Build]] |
| Poste de développement managé | [[GCP Cloud Workstations]] |
| Infrastructure as code | Terraform, Infrastructure Manager |
| CLI | gcloud |

Les services en lien ont leur propre note ; les autres sont cités pour situer l'offre.

## Comment choisir
- Un registre privé par fournisseur de déploiement, au plus près de l'exécution
- Authentifier la CI par fédération d'identité plutôt qu'avec des clés
- Poste de développement managé : quand une équipe doit partager le même environnement ou développer sans sortir les données du cloud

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
