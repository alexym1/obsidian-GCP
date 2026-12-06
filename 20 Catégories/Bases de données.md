---
type: categorie
aliases: []
---
## En bref
Bases managées : le fournisseur gère installation, sauvegardes, correctifs et haute disponibilité.

## Services par besoin
| Besoin | Google Cloud Platform |
|---|---|
| PostgreSQL / MySQL | [[GCP Cloud SQL]] |
| Relationnel à l'échelle mondiale, haute disponibilité | [[GCP Spanner]] |
| NoSQL document, applications mobiles et web | [[GCP Firestore]] |
| NoSQL colonnes larges, très gros volumes à faible latence | [[GCP Bigtable]] |
| Cache clé-valeur | Memorystore |

Les services en lien ont leur propre note ; les autres sont cités pour situer l'offre.

## Comment choisir
- Comparatif complet avec le stockage d'objets : [[Choisir un service de stockage de données]]
- PostgreSQL managé couvre la plupart des besoins applicatifs
- Relationnel au-delà d'une seule instance (échelle mondiale, 99,999 %) : [[GCP Spanner]]
- Documents flexibles, synchronisation temps réel et hors ligne côté client : [[GCP Firestore]]
- Séries temporelles, IoT, téraoctets lus et écrits par clé : [[GCP Bigtable]]
- Les entrepôts analytiques sont dans [[Data et analytics]]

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
