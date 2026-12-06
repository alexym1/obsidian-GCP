---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Conteneurs et Kubernetes]]"
modele: PaaS
doc: "https://cloud.google.com/kubernetes-engine/docs"
aliases: ["GKE", "Google Kubernetes Engine"]
verifie: 2026-11
---
## En bref
Kubernetes managé par Google. En mode Autopilot, Google gère aussi les nœuds et facture les ressources demandées par les pods ; en mode Standard, on gère soi-même les pools de nœuds.

## Cas d'usage
- Héberger plusieurs services conteneurisés qui partagent une même plateforme
- Charges ML nécessitant des GPU ou TPU orchestrés
- Applications déjà conçues pour Kubernetes (Helm, opérateurs)

## Exemple
```bash
gcloud container clusters create-auto cluster-ml --region=europe-west1
gcloud container clusters get-credentials cluster-ml --region=europe-west1
kubectl get nodes
```

## Points d'attention
- Un cluster GKE s'exécute dans un réseau VPC : sans VPC, pas de conteneurs (voir [[Connecter des réseaux à un VPC Google]])
- Plus de travail d'exploitation que Cloud Run : à choisir quand Kubernetes apporte un vrai besoin
- Un cluster a un coût de gestion fixe en plus des ressources consommées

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
- Concept : [[Connecter des réseaux à un VPC Google]]
- Concept : [[Architecture de Kubernetes]]
- Documentation : https://cloud.google.com/kubernetes-engine/docs
