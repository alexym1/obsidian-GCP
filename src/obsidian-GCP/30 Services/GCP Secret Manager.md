---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Identité et sécurité]]"
modele: PaaS
doc: "https://cloud.google.com/secret-manager/docs"
aliases: ["Secret Manager GCP"]
verifie: 2026-11
---
## En bref
Coffre à secrets versionné : mots de passe, clés d'API, certificats, lisibles par les applications autorisées via IAM.

## Cas d'usage
- Injecter un mot de passe de base de données dans un service Cloud Run
- Faire tourner un secret en créant une nouvelle version sans redéployer le code

## Exemple
```bash
printf '%s' "$DB_PASSWORD" | gcloud secrets create db-password --data-file=-
gcloud secrets versions access latest --secret=db-password
```

## Points d'attention
- Donner `secretmanager.secretAccessor` secret par secret, pas sur tout le projet
- Ne jamais écrire la valeur d'un secret dans un fichier versionné ni dans une note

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
- Catégorie : [[Identité et sécurité]]
- Documentation : https://cloud.google.com/secret-manager/docs
