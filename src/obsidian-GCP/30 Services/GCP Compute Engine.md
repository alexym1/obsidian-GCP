---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Calcul]]"
modele: IaaS
doc: "https://cloud.google.com/compute/docs"
aliases: ["Compute Engine", "GCE"]
verifie: 2026-11
---
## En bref
Machines virtuelles de Google Cloud. On choisit un type de machine (vCPU, mémoire, GPU éventuels), une image système et un disque ; la facturation se fait à la seconde, avec des remises automatiques pour usage soutenu et des Spot VMs jusqu'à 90 % moins chères mais interruptibles.

## Cas d'usage
- Héberger une application ou un outil qui a besoin d'un serveur complet (accès root, logiciels spécifiques)
- Entraîner ou servir un modèle sur GPU quand une plateforme managée ne convient pas
- Poste de travail distant pour développer au plus près des données (version managée : [[GCP Cloud Workstations]])

## Exemple
```bash
gcloud compute instances create vm-test \
  --zone=europe-west1-b \
  --machine-type=e2-standard-4 \
  --image-family=debian-12 --image-project=debian-cloud
gcloud compute ssh vm-test --zone=europe-west1-b
```

## Points d'attention
- Une VM s'exécute toujours dans un réseau VPC : sans VPC, pas d'instance (voir [[Connecter des réseaux à un VPC Google]])
- Une VM arrêtée ne coûte plus de calcul, mais ses disques et son IP réservée restent facturés
- Les Spot VMs peuvent être arrêtées à tout moment : à réserver aux traitements reprenables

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
- Concept : [[Connecter des réseaux à un VPC Google]]
- Documentation : https://cloud.google.com/compute/docs
