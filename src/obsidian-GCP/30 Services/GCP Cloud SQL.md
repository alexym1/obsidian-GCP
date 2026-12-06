---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Bases de données]]"
modele: PaaS
doc: "https://cloud.google.com/sql/docs"
aliases: ["Cloud SQL"]
verifie: 2026-11
---
## En bref
Bases relationnelles managées (PostgreSQL, MySQL, SQL Server) : Google gère les sauvegardes, les correctifs, la réplication et la haute disponibilité.

## Cas d'usage
- Base applicative d'une API ou d'un outil interne
- Stocker les métadonnées d'un pipeline (suivi des runs, référentiels)

## Exemple
```bash
gcloud sql instances create pg-dev \
  --database-version=POSTGRES_16 \
  --tier=db-custom-2-7680 \
  --region=europe-west1
gcloud sql connect pg-dev --user=postgres
```

## Points d'attention
- Se connecter de préférence par le Cloud SQL Auth Proxy ou une IP privée plutôt qu'une IP publique
- Une instance tourne en continu : penser à l'arrêter en développement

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
- Fournisseur : [[Google Cloud Platform]]
- Concept : [[Choisir un service de stockage de données]]
- Catégorie : [[Bases de données]]
- Documentation : https://cloud.google.com/sql/docs
