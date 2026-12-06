---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Réseau]]"
modele: IaaS
doc: "https://cloud.google.com/vpc/docs"
aliases: ["VPC GCP", "Virtual Private Cloud"]
verifie: 2026-11
---
## En bref
Réseau privé virtuel de Google Cloud. Un VPC est global ; ses sous-réseaux sont régionaux. Des règles de pare-feu filtrent le trafic, Cloud NAT donne un accès sortant sans IP publique et Private Google Access permet d'atteindre les APIs Google en privé.

## Cas d'usage
- Isoler des VMs et des bases dans un réseau privé
- Relier Cloud Run ou GKE à une base Cloud SQL en IP privée
- Interconnecter le cloud et un réseau d'entreprise (VPN, Interconnect)

## Exemple
```bash
gcloud compute networks create vpc-data --subnet-mode=custom
gcloud compute networks subnets create subnet-ew1 \
  --network=vpc-data --region=europe-west1 --range=10.10.0.0/24
```

## Points d'attention
- Planifier les plages d'adresses pour éviter les chevauchements avec d'autres réseaux
- Le VPC par défaut est permissif : créer des réseaux dédiés en production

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
- Catégorie : [[Réseau]]
- Concepts : [[Adresses IP et réseaux VPC]], [[Connecter des réseaux à un VPC Google]]
- Documentation : https://cloud.google.com/vpc/docs
