---
type: service
fournisseur:
categorie:
modele:
doc:
aliases: []
verifie: {{date:YYYY-MM}}
---
## En bref
<!-- Ce que fait le service et pourquoi on l'utilise, en 2-3 lignes. -->

## Cas d'usage
-

## Exemple
```bash

```

## Points d'attention
-

## Procédures liées
```base
filters:
  and:
    - 'type == "procedure"'
    - services.contains(this)
    - not:
        - file.inFolder("90 Templates")
views:
  - type: table
    name: Procédures
    order:
      - file.name
      - verifie
```

## Liens
- Fournisseur :
- Catégorie :
