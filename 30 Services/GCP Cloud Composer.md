---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Data et analytics]]"
modele: PaaS
doc: "https://cloud.google.com/composer/docs"
aliases: ["Cloud Composer", "Composer", "Airflow"]
verifie: 2026-11
---
## En bref
Apache Airflow managé : on décrit des workflows (DAG) en Python, Composer les planifie et les exécute en gérant l'infrastructure Airflow.

## Cas d'usage
- Orchestrer une chaîne ingestion → transformation → entraînement → publication
- Planifier des traitements dépendants les uns des autres avec reprise sur erreur

## Exemple
```bash
gcloud composer environments storage dags import \
  --environment=orchestration \
  --location=europe-west1 \
  --source=dags/mon_dag.py
```

## Points d'attention
- Un environnement Composer a un coût fixe non négligeable même sans DAG actif
- Pour une simple planification, Cloud Scheduler + Cloud Run jobs suffit souvent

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
- Catégorie : [[Data et analytics]]
- Documentation : https://cloud.google.com/composer/docs
