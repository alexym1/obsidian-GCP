---
type: categorie
aliases: []
---
## En bref
Qui peut faire quoi, et comment les applications s'authentifient : gestion des identités et des droits, secrets, clés de chiffrement et journaux d'audit.

## Services par besoin
| Besoin | Google Cloud Platform |
|---|---|
| Identités et droits | [[GCP IAM et comptes de service]] |
| Secrets | [[GCP Secret Manager]] |
| Clés de chiffrement | Cloud KMS |
| Journaux d'audit | Cloud Audit Logs |

Les services en lien ont leur propre note ; les autres sont cités pour situer l'offre.

## Comment choisir
- Principe du moindre privilège : rôles précis, au plus petit périmètre
- Identités applicatives sans secret longue durée (voir [[Comptes de service et identités applicatives]])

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
