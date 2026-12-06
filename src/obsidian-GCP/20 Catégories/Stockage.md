---
type: categorie
aliases: []
---
## En bref
Conserver des données : stockage d'objets (fichiers accessibles par API), disques attachés aux machines, partages de fichiers et archivage froid.

## Services par besoin
| Besoin | Google Cloud Platform |
|---|---|
| Stockage d'objets | [[GCP Cloud Storage]] |
| Disques de VM | Persistent Disk / Hyperdisk |
| Partage de fichiers | Filestore |
| Archivage froid | Classe Archive de Cloud Storage |

Les services en lien ont leur propre note ; les autres sont cités pour situer l'offre.

## Comment choisir
- Comparatif complet avec les bases de données : [[Choisir un service de stockage de données]]
- Stockage d'objets par défaut pour les données et artefacts
- Choisir la classe ou le niveau selon la fréquence d'accès
- Fréquence d'accès inconnue ou variable : laisser Autoclass choisir la classe de chaque objet ([[GCP Cloud Storage]])
- Partage de fichiers uniquement si une application exige un système de fichiers partagé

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
