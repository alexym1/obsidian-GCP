---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Observabilité]]"
modele: Serverless
doc: "https://docs.cloud.google.com/stackdriver/docs"
aliases: ["Google Cloud Observability", "Cloud Observability", "Google Cloud Operations Suite", "Stackdriver"]
verifie: 2026-11
---
## En bref
Suite de services managés qui collecte et relie la télémétrie des applications : journaux (ce qui s'est passé), métriques (combien, à quelle fréquence) et traces (par où passe une requête). Elle couvre les ressources Google Cloud comme celles hébergées ailleurs. Logging, Monitoring et Trace sont activés par défaut dans chaque projet.

| Composant | Rôle |
|---|---|
| Cloud Logging, Cloud Monitoring | Journaux, métriques, tableaux de bord, alertes — voir [[GCP Cloud Logging et Monitoring]] |
| Cloud Trace | Traçage distribué : latence de chaque étape d'une requête entre services |
| Cloud Profiler | Profilage continu CPU et mémoire en production |
| Error Reporting | Regroupe les exceptions identiques et suit leur fréquence |
| Managed Service for Prometheus | Prometheus managé, notamment pour [[GCP Google Kubernetes Engine]] |

## Cas d'usage
- Définir un SLO (ex. 99 % des requêtes en moins de 2 s) et alerter quand le budget d'erreur s'épuise
- Trouver l'étape lente d'un pipeline RAG ou d'un agent IA grâce aux traces (appels d'outils, appels MCP, appels au modèle)
- Analyser les journaux en SQL avec Log Analytics, adossé à [[GCP BigQuery]]
- Instrumenter une application avec OpenTelemetry pour envoyer traces et métriques sans dépendre d'une bibliothèque propriétaire

## Exemple
```bash
# Vérifier les services d'observabilité actifs dans le projet
gcloud services list --enabled --project=<project_id> \
  | grep -E "logging|monitoring|cloudtrace|cloudprofiler|clouderrorreporting"

# Activer Profiler et Error Reporting (non activés par défaut)
gcloud services enable cloudprofiler.googleapis.com \
  clouderrorreporting.googleapis.com --project=<project_id>
```

## Points d'attention
- La facture suit le volume ingéré (journaux, spans de trace, métriques personnalisées) : filtrer les journaux verbeux et échantillonner les traces
- Propager le contexte de trace entre services (en-têtes `traceparent`), sinon une requête apparaît en morceaux
- Relier journaux et traces en écrivant l'identifiant de trace dans les journaux structurés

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
- Voir aussi : [[GCP Cloud Logging et Monitoring]]
- Documentation : https://docs.cloud.google.com/stackdriver/docs
