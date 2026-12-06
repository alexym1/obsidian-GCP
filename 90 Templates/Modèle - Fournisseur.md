---
type: fournisseur
siege:
cli:
console:
doc:
aliases: []
verifie: {{date:YYYY-MM}}
---
## En bref

## Points forts
-

## Points d'attention
-

## Organisation des ressources

## Régions en Europe

## Outils
-

## Services décrits
```base
filters:
  and:
    - 'type == "service"'
    - fournisseur == this
    - not:
        - file.inFolder("90 Templates")
views:
  - type: table
    name: Services
    groupBy:
      property: categorie
      direction: ASC
    order:
      - file.name
      - modele
```

## Liens
- [[00 Accueil]]
