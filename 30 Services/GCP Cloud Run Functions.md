---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Calcul]]"
modele: Serverless
doc: "https://cloud.google.com/run/docs/functions/comparison"
aliases: ["Cloud Run functions", "Cloud Functions", "Cloud Functions 2nd gen", "Fonctions serverless"]
verifie: 2026-11
---
## En bref
Fonctions serverless de Google Cloud : on fournit uniquement le code d'une fonction, Google la conteneurise automatiquement et la déploie comme un service [[GCP Cloud Run]]. La fonction s'exécute à la demande — appel HTTP ou événement — et le nombre d'instances suit la charge, jusqu'à zéro. C'est le nouveau nom de Cloud Functions (2nd gen).

## Caractéristiques
- **Deux types de fonctions** :
  - **HTTP** : la fonction reçoit une URL `run.app` (webhook, petite API) ;
  - **Événementielle** (format CloudEvents) : déclenchée par un événement via Eventarc — dépôt d'un fichier dans [[GCP Cloud Storage]], message [[GCP Pub-Sub]], ou plus de 90 sources via les journaux d'audit.
- **Langages** : Node.js, Python, Go, Java, .NET, Ruby, PHP ; le runtime est choisi par une image de base (`python312`, `nodejs22`…).
- **Limites** : jusqu'à 60 min par requête HTTP (9 min en événementiel avec l'API Cloud Functions), 16 Gio de mémoire et 4 vCPU par instance, jusqu'à 1 000 requêtes simultanées par instance.
- **Mêmes options qu'un service Cloud Run** : répartition du trafic entre révisions, accès direct au VPC, GPU, montage de volumes.
- **Générations** :

| | Cloud Run functions (ex-2nd gen) | Cloud Run functions (1st gen) |
|---|---|---|
| Durée maximale | 60 min (HTTP) | 9 min |
| Taille d'instance | 16 Gio, 4 vCPU | 8 Go, 2 vCPU |
| Requêtes simultanées par instance | Jusqu'à 1 000 | 1 |
| Sources d'événements | Tout Eventarc | 7 sources directes |
| Répartition du trafic | Oui | Non |

## Cas d'usage
- Traiter un fichier dès qu'il arrive dans un bucket (conversion, extraction, découpage pour un pipeline RAG)
- Consommer les messages d'un sujet Pub/Sub
- Webhook ou petite API HTTP sans écrire de Dockerfile
- Colle entre services : réagir à un événement d'audit, notifier, déclencher un pipeline

## Exemple
```python
# main.py — requirements.txt : functions-framework
import functions_framework

@functions_framework.http
def bonjour(request):
    nom = request.args.get("nom", "monde")
    return f"Bonjour {nom} !"
```
```bash
# Déployer la fonction HTTP depuis le code source
gcloud run deploy bonjour \
  --source . \
  --function bonjour \
  --base-image python312 \
  --region europe-west1 \
  --no-allow-unauthenticated

# Déclencher une fonction événementielle à chaque fichier déposé dans un bucket
gcloud eventarc triggers create trig-depot-fichier \
  --location=europe-west1 \
  --destination-run-service=traiter-fichier \
  --destination-run-region=europe-west1 \
  --event-filters="type=google.cloud.storage.object.v1.finalized" \
  --event-filters="bucket=<bucket>" \
  --service-account=<compte_de_service>@<project_id>.iam.gserviceaccount.com
```

## Points d'attention
- Le déploiement depuis le code source utilise Cloud Build et Artifact Registry : ces API doivent être activées
- Le compte de service du déclencheur Eventarc doit avoir le droit d'invoquer la fonction
- Le type d'événement d'un déclencheur ne se modifie pas : il faut en créer un nouveau
- Une fonction créée avec l'API Cloud Run ne se modifie plus avec l'API Cloud Functions (`gcloud functions`) : choisir un outil et s'y tenir
- Démarrage à froid quand la fonction est à zéro instance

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
- Catégorie : [[Calcul]]
- Voir aussi : [[GCP Cloud Run]], [[GCP Pub-Sub]], [[GCP Cloud Storage]]
- Concept : [[IaaS, PaaS, SaaS et serverless]]
- Documentation : https://cloud.google.com/run/docs/functions/comparison
