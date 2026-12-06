---
type: fournisseur
siege: États-Unis
cli: gcloud
console: "https://console.cloud.google.com"
doc: "https://cloud.google.com/docs"
aliases: ["GCP", "Google Cloud"]
verifie: 2026-11
---
## En bref
Cloud public de Google. Il est reconnu pour la data (BigQuery), l'IA (modèles Gemini, TPU, Gemini Enterprise Agent Platform — ex-Vertex AI) et Kubernetes, que Google a créé. Son réseau mondial privé permet des VPC globaux. Le projet est l'unité de base : chaque ressource, API activée et facture y est rattachée.

## Points forts
- Data et analytics serverless (BigQuery, Dataflow, Pub/Sub)
- IA : modèles Gemini, TPU, plateforme ML et agents
- Kubernetes (GKE) et conteneurs serverless (Cloud Run)
- Modèle de projets simple et IAM homogène

## Points d'attention
- Renommages fréquents des produits IA : vérifier le nom actuel dans la documentation
- Les APIs doivent être activées projet par projet avant usage
- Nombre de régions en Europe plus limité : vérifier la disponibilité du service dans la région voulue

## Organisation des ressources
Organisation → dossiers → projets → ressources. Les droits IAM et les étiquettes (labels) se posent à chaque niveau et sont hérités.
Voir [[Organisation des ressources]].

## Régions en Europe
europe-west1 (Belgique), europe-west4 (Pays-Bas), europe-west9 (Paris), europe-west3 (Francfort), entre autres ; chaque région compte plusieurs zones (`-a`, `-b`, `-c`).
Voir [[Régions et zones de disponibilité]].

## Outils
- Console web : console.cloud.google.com
- CLI : `gcloud` (et `bq` pour BigQuery) ; Cloud Shell dans le navigateur
- Infrastructure as code : Terraform (provider google), Infrastructure Manager
- Identifiants locaux : Application Default Credentials (ADC)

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

## Procédures
```base
filters:
  and:
    - 'type == "procedure"'
    - fournisseur == this
    - not:
        - file.inFolder("90 Templates")
views:
  - type: table
    name: Procédures
    order:
      - file.name
      - services
      - verifie
```

## Carte mentale
![[Mapping GCP.png]]

## Liens
- [[00 Accueil]]
