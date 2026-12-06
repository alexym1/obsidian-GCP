---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[DevOps et CI-CD]]"
modele: PaaS
doc: "https://cloud.google.com/workstations/docs"
aliases: ["Cloud Workstations", "Workstations"]
verifie: 2026-11
---
## En bref
Environnements de développement managés : un administrateur définit une fois l'environnement (machine, image de conteneur, IDE, droits) et chaque développeur obtient un poste identique, prêt à l'emploi, sans rien installer. Le poste tourne sur une VM GCP Compute Engine dans le VPC du projet ; on y accède depuis le navigateur, un IDE local ou en SSH.

## Architecture
- **Cluster** : regroupe les postes d'une région et les rattache à un réseau [[GCP VPC]] (sans lien avec un cluster GKE).
- **Configuration** : modèle qui fixe le type de machine, le disque persistant, l'image de conteneur, l'IDE, les délais d'arrêt et les accès IAM.
- **Workstation** : le poste d'un développeur, créé à partir d'une configuration, démarré et arrêté à la demande. Il reprend la dernière version de la configuration à chaque redémarrage.

## Cas d'usage
- Donner à une équipe le même environnement de dev, prêt en quelques minutes pour un nouvel arrivant
- Développer au plus près des données et des services privés du VPC, sans copier les données sur un portable
- Disposer ponctuellement d'une machine puissante ou avec GPU pour du ML, arrêtée quand on ne s'en sert pas
- Imposer un environnement maîtrisé (image validée, pas de données en local) pour des projets sensibles

## Exemple
```bash
# Démarrer son poste puis s'y connecter en SSH
gcloud workstations start <workstation> \
  --project=<project_id> --region=europe-west1 \
  --cluster=<cluster> --config=<config>
gcloud workstations ssh <workstation> \
  --project=<project_id> --region=europe-west1 \
  --cluster=<cluster> --config=<config>

# Ou ouvrir un tunnel pour VS Code Remote-SSH / un IDE JetBrains local
gcloud workstations start-tcp-tunnel <workstation> 22 \
  --project=<project_id> --region=europe-west1 \
  --cluster=<cluster> --config=<config> \
  --local-host-port=localhost:2222
```

## Points d'attention
- Facturation en plusieurs parts : calcul et disques au tarif Compute Engine, frais de gestion par vCPU et par heure tant que le poste tourne, et frais fixes par cluster et par heure, dus même si aucun poste n'est utilisé — mutualiser un cluster entre plusieurs développeurs
- Un poste arrêté ne paie plus le calcul ni les frais de gestion, mais son disque persistant reste facturé
- Régler les délais d'inactivité et de durée maximale dans la configuration pour arrêter automatiquement les postes oubliés
- Sans disque persistant pour `/home`, tout ce qui est sur le poste est perdu à l'arrêt
- Les modifications d'une configuration ne s'appliquent qu'au redémarrage des postes
- Les commandes `gcloud workstations` attendent toujours le quadruplet région / cluster / configuration / poste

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
- Catégorie : [[DevOps et CI-CD]]
- Voir aussi : [[GCP Compute Engine]], [[GCP IAM et comptes de service]]
- Documentation : https://cloud.google.com/workstations/docs
