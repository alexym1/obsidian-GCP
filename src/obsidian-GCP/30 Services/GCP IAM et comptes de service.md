---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Identité et sécurité]]"
modele: PaaS
doc: "https://cloud.google.com/iam/docs"
aliases: ["Cloud IAM", "Service Account", "Compte de service GCP"]
verifie: 2026-11
---
## En bref
Gestion des accès de Google Cloud : on accorde des rôles (ensembles de permissions) à des principaux — utilisateurs, groupes, comptes de service — sur une ressource, un projet, un dossier ou l'organisation. Les comptes de service sont les identités des applications.

## Fonctionnement
Une stratégie IAM (policy) définit **qui** peut faire **quoi** sur **quelles ressources**.

### Qui : les principaux
Le « qui » d'une stratégie est appelé un **principal**. Chaque principal a son propre identifiant, généralement une adresse e-mail. Il peut s'agir :
- d'un compte Google ;
- d'un groupe Google ;
- d'un compte de service ;
- d'un domaine Cloud Identity.

### Quoi : les rôles
- Un rôle est un ensemble de permissions. Accorder un rôle à un principal lui accorde toutes les permissions qu'il contient.
- Exemple : pour gérer des instances de machines virtuelles dans un projet, il faut pouvoir créer, supprimer, démarrer, arrêter et modifier des VM. Ces permissions sont regroupées dans un rôle pour être plus faciles à comprendre et à gérer.

### Héritage
- Un rôle accordé sur un élément de la [[Organisation des ressources|hiérarchie des ressources]] s'applique à cet élément et à tout ce qui se trouve en dessous.

### Stratégies de refus
- Des règles de refus (deny) empêchent certains principaux d'utiliser certaines permissions, quels que soient les rôles qui leur sont accordés.
- IAM vérifie toujours les stratégies de refus **avant** les stratégies d'autorisation.
- Comme les autorisations, les refus sont hérités dans la hiérarchie des ressources.

## Types de rôles
| Type           | Portée                                                       | Exemples                                     | Niveaux d'application                  |
| -------------- | ------------------------------------------------------------ | -------------------------------------------- | -------------------------------------- |
| De base        | Très large : sur un projet, touche toutes ses ressources     | Owner, Editor, Viewer                        | Projet, dossier, organisation          |
| Prédéfini      | Spécifique à un service, défini par Google                   | `roles/compute.instanceAdmin`                | Défini par le service                  |
| Personnalisé   | Permissions choisies exactement par l'administrateur         | Un rôle `instanceOperator` (démarrer/arrêter des VM sans les reconfigurer) | Projet ou organisation uniquement (pas dossier) |

### Rôles de base
| Rôle                          | Accéder aux ressources | Modifier les ressources | Gérer rôles et permissions | Configurer la facturation |
| ----------------------------- | :--------------------: | :---------------------: | :------------------------: | :-----------------------: |
| Viewer (lecteur)              | Oui                    | Non                     | Non                        | Non                       |
| Editor (éditeur)              | Oui                    | Oui                     | Non                        | Non                       |
| Owner (propriétaire)          | Oui                    | Oui                     | Oui                        | Oui                       |
| Administrateur de facturation | Non                    | Non                     | Non                        | Oui                       |

- L'administrateur de facturation permet de confier le contrôle de la facturation d'un projet à quelqu'un sans lui donner le droit de modifier les ressources. En pratique, il s'agit du rôle `roles/billing.admin`, attribué sur le compte de facturation.

### Rôles prédéfinis
- Chaque service Google Cloud propose ses propres rôles prédéfinis et définit où ils peuvent être appliqués.
- Exemple avec Compute Engine (VM en tant que service) : le rôle `instanceAdmin` peut être appliqué aux ressources Compute Engine d'un projet, d'un dossier ou de toute l'organisation. Celui qui le détient peut effectuer un ensemble précis d'actions prédéfinies.

### Rôles personnalisés
- Utiles pour appliquer le **principe du moindre privilège** : chaque personne reçoit le minimum de droits nécessaires à son travail.
- Deux points à savoir avant d'en créer :
  - Il faut maintenir soi-même les permissions qui les composent ; certaines organisations préfèrent donc s'en tenir aux rôles prédéfinis.
  - Ils ne s'appliquent qu'au niveau du projet ou de l'organisation, pas au niveau d'un dossier.

## Cas d'usage
- Donner à un pipeline uniquement les droits de lecture sur un bucket
- Travailler depuis un poste en empruntant l'identité d'un compte de service (impersonation)
- Authentifier GitHub Actions sans clé grâce à Workload Identity Federation

## Exemple
```bash
gcloud iam service-accounts create sa-pipeline
gcloud projects add-iam-policy-binding <project_id> \
  --member="serviceAccount:sa-pipeline@<project_id>.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

## Points d'attention
- Éviter les clés JSON de compte de service : préférer l'impersonation ou la fédération d'identité
- Préférer des rôles prédéfinis précis aux rôles de base (Owner, Editor) : ceux-ci sont trop larges dès que plusieurs personnes travaillent sur un projet contenant des données sensibles
- Un refus l'emporte toujours sur une autorisation
- Un rôle personnalisé demande de la maintenance et ne peut pas être appliqué à un dossier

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
- Catégorie : [[Identité et sécurité]]
- Concept : [[Organisation des ressources]]
- Documentation : https://cloud.google.com/iam/docs
