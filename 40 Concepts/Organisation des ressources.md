---
type: concept
aliases: ["Hiérarchie des ressources"]
verifie: 2026-11
---
## En bref
Google Cloud Platform range ses ressources dans une hiérarchie à quatre niveaux. Elle sert à trois choses : délimiter les droits (hérités vers le bas), regrouper la facturation et appliquer des règles communes. Bien la concevoir dès le départ évite des migrations coûteuses.

## Chez Google Cloud Platform
Du bas vers le haut :

| Niveau | Rôle                                | Google Cloud Platform  |
| ------ | ----------------------------------- | ---------------------- |
| 1      | Éléments concrets                   | Ressources             |
| 2      | Unité de facturation et d'isolation | Projets                |
| 3      | Regroupement                        | Dossiers (et sous-dossiers) |
| 4      | Racine                              | Nœud d'organisation    |

### Ressources
Machines virtuelles, buckets Cloud Storage, tables BigQuery, ou tout autre élément de Google Cloud. Chaque ressource appartient à exactement un projet.

### Projets
- Base pour activer et utiliser les services Google Cloud : gestion des API, activation de la facturation, ajout ou retrait de collaborateurs, activation d'autres services Google.
- Chaque projet est une entité distincte sous le nœud d'organisation. Facturés et gérés séparément, les projets peuvent avoir des propriétaires et des utilisateurs différents.
- Trois attributs d'identification :

| Attribut          | Attribué par  | Unique             | Modifiable              | Usage                                              |
| ----------------- | ------------- | ------------------ | ----------------------- | -------------------------------------------------- |
| ID du projet      | Google        | Oui (globalement)  | Non (immuable)          | Indiquer à Google Cloud le projet exact à utiliser |
| Nom du projet     | L'utilisateur | Non                | Oui, à tout moment      | Libellé lisible                                    |
| Numéro du projet  | Google        | Oui                | Non                     | Suivi interne des ressources par Google Cloud      |

- **Resource Manager** : API pour gérer les projets par programmation. Elle permet de lister tous les projets associés à un compte, d'en créer, de les mettre à jour, de les supprimer et même de récupérer des projets supprimés. Accessible via l'API RPC et l'API REST.

### Dossiers
- Permettent d'attribuer des stratégies aux ressources au niveau de granularité choisi.
- Un dossier peut contenir des projets, d'autres dossiers, ou les deux.
- Exemple : regrouper les projets par département de l'entreprise.
- Permettent de déléguer des droits d'administration pour que les équipes travaillent de façon autonome.
- Deux projets gérés par la même équipe : placer les stratégies dans un dossier commun plutôt que de les dupliquer sur chaque projet (fastidieux, source d'erreurs, et toute modification devrait être faite à deux endroits).
- Nécessitent un nœud d'organisation.

### Nœud d'organisation
- Ressource au sommet de la hiérarchie : tout ce qui est rattaché au compte (dossiers, projets, ressources) se trouve en dessous. Dossiers et projets sont ses « enfants ».
- Rôles spécifiques, par exemple :
  - **Administrateur des règles d'administration** : seules les personnes habilitées peuvent modifier les stratégies.
  - **Créateur de projets** : contrôle qui peut créer des projets, et donc qui peut dépenser de l'argent.
- Création :
  - Client Google Workspace : les projets appartiennent automatiquement au nœud d'organisation du domaine.
  - Sinon : le générer avec Cloud Identity (plateforme Google de gestion des identités, des accès, des applications et des terminaux).
- Une fois créé, tout membre du domaine peut toujours créer des projets et des comptes de facturation, comme avant.

## Stratégies et héritage
- Les stratégies (policies) peuvent être définies au niveau du projet, du dossier et du nœud d'organisation. Certains services permettent aussi de les appliquer à des ressources individuelles.
- Elles sont héritées vers le bas : une stratégie appliquée à un dossier s'applique à tous les projets qu'il contient.

## À retenir
- Quatre niveaux : ressources → projets → dossiers → nœud d'organisation.
- Les droits accordés à un niveau sont hérités par tout ce qui est en dessous.
- L'ID du projet est unique et immuable ; le nom est libre et modifiable.
- Séparer les environnements (dev, prod) dans des projets distincts.
- Utiliser les dossiers pour mutualiser les stratégies plutôt que de les dupliquer.

## Liens
- [[00 Accueil]]
