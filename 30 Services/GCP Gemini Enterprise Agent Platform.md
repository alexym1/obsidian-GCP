---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[IA et ML]]"
modele: PaaS
doc: "https://cloud.google.com/vertex-ai/docs"
aliases: ["Vertex AI", "Agent Platform", "AI Platform"]
verifie: 2026-11
---
## En bref
Plateforme IA de Google Cloud, nouveau nom de Vertex AI depuis avril 2026. Elle réunit l'entraînement et le déploiement de modèles (jobs, endpoints, registre de modèles, pipelines), l'accès aux modèles Gemini et à un catalogue de modèles tiers, et des outils pour construire et gouverner des agents.

## Cas d'usage
- Entraîner un modèle sur des machines dédiées puis le servir derrière un endpoint
- Appeler Gemini ou un autre modèle du catalogue dans une application RAG
- Industrialiser une chaîne ML avec des pipelines et un registre de modèles

## Exemple
```bash
gcloud ai models list --region=europe-west1
gcloud ai endpoints list --region=europe-west1
```

## Points d'attention
- Nom récent : la documentation et les SDK mentionnent encore souvent « Vertex AI »
- Un endpoint déployé facture ses nœuds en continu, même sans requête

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
- Catégorie : [[IA et ML]]
- Documentation : https://cloud.google.com/vertex-ai/docs
