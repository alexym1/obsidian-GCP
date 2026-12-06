---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Conteneurs et Kubernetes]]"
modele: Serverless
doc: "https://cloud.google.com/run/docs"
aliases: ["Cloud Run", "Cloud Run jobs"]
verifie: 2026-11
---
## En bref
Exécute des conteneurs sans gérer de serveur : Cloud Run démarre des instances à la demande, adapte leur nombre au trafic (jusqu'à zéro) et facture le temps d'exécution. Il couvre trois formes : services HTTP, jobs batch (Cloud Run jobs) et fonctions ([[GCP Cloud Run Functions]], ex-Cloud Functions).

## Cas d'usage
- Exposer un modèle ou une API FastAPI empaquetée dans une image Docker
- Lancer un traitement batch planifié avec Cloud Run jobs + Cloud Scheduler
- Réagir à un événement (fichier déposé dans un bucket, message Pub/Sub) avec une fonction

## Exemple
```bash
gcloud run deploy mon-api \
  --image=europe-west1-docker.pkg.dev/<project_id>/<repository>/mon-api:0.1.0 \
  --region=europe-west1 \
  --port=8000 \
  --no-allow-unauthenticated
```

## Points d'attention
- Démarrage à froid quand le service est à zéro instance : fixer un minimum d'instances si la latence compte
- Le service tourne sous un compte de service : lui donner uniquement les rôles nécessaires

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
- Catégorie : [[Conteneurs et Kubernetes]]
- Voir aussi : [[GCP Cloud Run Functions]]
- Documentation : https://cloud.google.com/run/docs
