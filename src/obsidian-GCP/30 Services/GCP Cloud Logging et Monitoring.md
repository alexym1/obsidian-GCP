---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Observabilité]]"
modele: Serverless
doc: "https://cloud.google.com/logging/docs"
aliases: ["Cloud Logging", "Cloud Monitoring"]
verifie: 2026-11
---
## En bref
Les deux piliers de [[GCP Cloud Observability]] : Cloud Logging centralise les journaux de tous les services, Cloud Monitoring collecte les métriques, construit des tableaux de bord et déclenche des alertes.

## Cas d'usage
- Retrouver les erreurs d'un service Cloud Run
- Alerter quand la latence ou le taux d'erreur d'une API dépasse un seuil
- Exporter les journaux vers BigQuery pour les analyser

## Exemple
```bash
gcloud logging read \
  'resource.type="cloud_run_revision" AND severity>=ERROR' \
  --limit=20 --freshness=1d
```

## Points d'attention
- Le volume de journaux ingéré est facturé au-delà d'un quota gratuit : filtrer les journaux verbeux
- Écrire des journaux structurés (JSON) pour pouvoir les filtrer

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
- Catégorie : [[Observabilité]]
- Voir aussi : [[GCP Cloud Observability]]
- Documentation : https://cloud.google.com/logging/docs
