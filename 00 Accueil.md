---
type: moc
---
# Google Cloud

Point d'entrée du coffre Google Cloud. Il décrit [[Google Cloud Platform]], ses principaux services avec un exemple chacun et des procédures pas à pas. Règles d'écriture : [[Conventions du coffre]].

## Fournisseur
- [[Google Cloud Platform]] — data, IA et Kubernetes, réseau mondial

## Catégories
- [[Calcul]] — machines virtuelles, fonctions et jobs
- [[Conteneurs et Kubernetes]] — conteneurs serverless et Kubernetes managé
- [[Stockage]] — objets, disques, fichiers et archives
- [[Bases de données]] — bases relationnelles, NoSQL et caches managés
- [[Data et analytics]] — entrepôts, traitements, messagerie et orchestration
- [[IA et ML]] — plateformes ML, modèles génératifs et GPU
- [[Réseau]] — réseaux privés, NAT, équilibrage et DNS
- [[Identité et sécurité]] — identités, droits, secrets et clés
- [[DevOps et CI-CD]] — registres, intégration continue et IaC
- [[Observabilité]] — journaux, métriques, traces et alertes
- [[Facturation et gouvernance]] — hiérarchie, coûts, quotas et étiquettes

## Concepts
- [[Organisation des ressources]]
- [[Régions et zones de disponibilité]]
- [[Adresses IP et réseaux VPC]]
- [[Connecter des réseaux à un VPC Google]]
- [[Choisir un service de stockage de données]]
- [[Modèle de responsabilité partagée]]
- [[IaaS, PaaS, SaaS et serverless]]
- [[Comptes de service et identités applicatives]]
- [[Émulateurs locaux de services cloud]]
- [[Architecture de Kubernetes]]

## Procédures
```base
filters:
  and:
    - 'type == "procedure"'
    - not:
        - file.inFolder("90 Templates")
views:
  - type: table
    name: Procédures
    order:
      - file.name
      - fournisseur
      - services
      - verifie
```

## Tous les services
```base
filters:
  and:
    - 'type == "service"'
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
      - categorie
      - modele
```
