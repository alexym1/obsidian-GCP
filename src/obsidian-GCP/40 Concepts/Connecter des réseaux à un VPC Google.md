---
type: concept
aliases: ["Connecting networks to Google VPC", "Interconnexion réseau", "Connectivité hybride", "Cloud VPN", "Cloud Interconnect"]
services: ["[[GCP VPC]]", "[[GCP Compute Engine]]", "[[GCP Google Kubernetes Engine]]"]
verifie: 2026-11
---
## En bref
Relier un réseau VPC à un autre réseau — réseau sur site (on-premises) ou réseau hébergé chez un autre fournisseur cloud. Le choix dépend de trois critères : faut-il une connectivité entre adresses privées, la connexion internet actuelle suffit-elle (débit, performance, sécurité), et peut-on installer et gérer son propre équipement dans un point de présence (PoP) Google.

## Pourquoi c'est important
Le réseau VPC est un prérequis : sans lui, on ne peut créer ni instances de VM [[GCP Compute Engine]], ni conteneurs [[GCP Google Kubernetes Engine]], ni applications App Engine en environnement flexible. Relier le VPC à d'autres réseaux revient donc à rendre ces charges de travail accessibles depuis le reste du système d'information, et inversement.

## Chez Google Cloud Platform
| Option | Principe | Adressage privé | Équipement dans un PoP Google | SLA Google |
|---|---|---|---|---|
| Cloud VPN | Tunnel chiffré sur internet | Oui | Non | — |
| Direct Peering | Routeur du client dans le même centre de données qu'un PoP Google | Non (IP publiques) | Oui | Non |
| Carrier Peering | Accès via le réseau d'un opérateur partenaire | Non (IP publiques) | Non | Non |
| Dedicated Interconnect | Circuit privé et direct vers Google | Oui | Oui (colocation) | Jusqu'à 99,99 % si la topologie respecte les spécifications Google |
| Partner Interconnect | Connexion privée via un fournisseur de services partenaire | Oui | Non | Jusqu'à 99,99 % côté Google si la topologie respecte les spécifications |
| Cross-Cloud Interconnect | Lien physique dédié entre Google et un autre fournisseur cloud | Oui | Non (provisionné par Google) | — |

### Cloud VPN et Cloud Router
- Cloud VPN crée un « tunnel » sur internet entre le réseau sur site et le VPC.
- **Cloud Router** rend la connexion dynamique : il échange les routes entre les deux réseaux via le protocole BGP (Border Gateway Protocol).
- Exemple : un nouveau sous-réseau ajouté au VPC est automatiquement annoncé au réseau sur site, sans configuration manuelle des routes.
- Limite : passer par internet ne convient pas toujours, pour des raisons de sécurité ou de fiabilité de la bande passante.

### Peering (Direct et Carrier)
- **Peering** : placer un routeur dans le même centre de données public qu'un point de présence Google pour échanger le trafic entre réseaux. Google dispose de PoP dans le monde entier.
- **Direct Peering** : pour ceux qui sont déjà présents dans un PoP Google ou prêts à louer un espace de colocation et à y installer et maintenir leur équipement de routage.
- **Carrier Peering** : pour ceux qui ne sont pas dans un PoP ; un partenaire du programme Carrier Peering donne un accès direct, à travers son réseau, à Google Workspace et aux produits Google Cloud exposés par une ou plusieurs adresses IP publiques.
- Limite : le peering n'est couvert par aucun SLA Google.

### Dedicated Interconnect
- Une ou plusieurs connexions privées et directes vers Google.
- SLA jusqu'à 99,99 % si la topologie respecte les spécifications Google.
- Peut être secouru par un Cloud VPN pour encore plus de fiabilité.
- Option à privilégier quand la disponibilité de l'interconnexion est critique.

### Partner Interconnect
- Connectivité entre le réseau sur site et le VPC via un fournisseur de services pris en charge.
- Utile quand le centre de données ne peut pas atteindre une installation de colocation Dedicated Interconnect, ou quand les besoins ne justifient pas une connexion entière de 10 Gbit/s.
- Configurable selon le besoin de disponibilité : services critiques ou applications tolérant des interruptions.
- Google n'est responsable ni de la partie fournie par le prestataire tiers, ni des problèmes hors de son réseau.

### Cross-Cloud Interconnect
- Connectivité dédiée à haut débit entre Google Cloud et un autre fournisseur cloud pris en charge : Google provisionne un lien physique entre son réseau et celui de l'autre fournisseur.
- Permet d'appairer son VPC avec son réseau hébergé chez l'autre fournisseur ; soutient une stratégie multicloud intégrée.
- Atouts : complexité réduite, transfert de données de site à site, chiffrement.
- Deux tailles de connexion : 10 Gbit/s ou 100 Gbit/s.

## Comment choisir
Trois questions :
1. Des serveurs ou postes sur site en adressage privé doivent-ils joindre des ressources Google Cloud en adressage privé ?
2. Le débit et la performance de la connexion actuelle vers Google répondent-ils aux besoins métier ?
3. Dispose-t-on déjà — ou accepte-t-on d'installer et de gérer — un équipement d'accès et de routage dans un PoP Google ?

| Privé ↔ privé ? | Connexion actuelle suffisante ? | Équipement dans un PoP ? | Option |
|---|---|---|---|
| Oui | Oui | — | Cloud VPN |
| Oui | Non | Oui | Dedicated Interconnect |
| Oui | Non | Non (ou préférence pour un intermédiaire) | Partner Interconnect |
| Non | Oui | — | Adresses IP publiques |
| Non | Non | Oui | Direct Peering |
| Non | Non | Non (ou préférence pour un intermédiaire) | Carrier Peering |

Pour relier Google Cloud à un autre fournisseur cloud : Cross-Cloud Interconnect.

![[Arbre de décision - connecter des réseaux à un VPC Google.png]]

### Relier des serveurs sur site : débit et chiffrement
Une fois la connectivité privée retenue, un second arbre précise l'option selon le débit nécessaire et la gestion du chiffrement :
1. **Faut-il une bande passante dédiée et élevée ?**
   - Non → **Cloud VPN** si le chiffrement géré par Google convient ; sinon, **tunnels de chiffrement autogérés**.
   - Oui → question 2.
2. **Faut-il au moins 10 Gbit/s de bande passante dédiée ?**
   - Oui → **Dedicated Interconnect**.
   - Non → **Partner Interconnect**, puis question 3.
3. **Gère-t-on soi-même le peering BGP (Partner Interconnect) ?**
   - Oui → **Partner Interconnect de niveau 2 (L2)** : le client établit la session BGP avec Cloud Router.
   - Non → **Partner Interconnect de niveau 3 (L3)** : le fournisseur partenaire se charge du BGP.
4. **Chiffrement (facultatif, Dedicated ou Partner Interconnect)** : le trafic Interconnect n'est pas chiffré par défaut.
   - Chiffrement géré par Google → **Cloud VPN over Cloud Interconnect** (tunnels VPN qui empruntent l'Interconnect).
   - Sinon → **tunnels de chiffrement autogérés**.

| Besoin | Option |
|---|---|
| Débit modéré, chiffrement géré par Google | Cloud VPN |
| Débit modéré, chiffrement maîtrisé par le client | Tunnels de chiffrement autogérés |
| Débit dédié ≥ 10 Gbit/s | Dedicated Interconnect |
| Débit dédié < 10 Gbit/s, BGP géré par le client | Partner Interconnect L2 |
| Débit dédié < 10 Gbit/s, BGP géré par le partenaire | Partner Interconnect L3 |
| Interconnect + chiffrement géré par Google | Cloud VPN over Cloud Interconnect |

![[Arbre de décision - connecter des serveurs sur site à Google Cloud.png]]

## À retenir
- Pas de VPC, pas de VM Compute Engine, de conteneurs GKE ni d'App Engine flexible : la connectivité du VPC conditionne celle de ces charges de travail.
- Besoin privé et internet suffisant → Cloud VPN, avec Cloud Router pour des routes dynamiques (BGP).
- Le peering ne donne accès qu'aux services exposés en IP publiques et n'a pas de SLA.
- Interconnect (Dedicated ou Partner) pour du privé à haute performance, avec un SLA jusqu'à 99,99 % si la topologie est conforme.
- Partner Interconnect et Carrier Peering passent par un intermédiaire, sans équipement à gérer dans un PoP.
- Seuil de 10 Gbit/s dédiés : au-dessus, Dedicated Interconnect ; en dessous, Partner Interconnect (L2 si l'on gère le BGP, L3 sinon).
- Interconnect n'est pas chiffré par défaut : ajouter Cloud VPN over Cloud Interconnect ou des tunnels autogérés.

## Liens
- Services : [[GCP VPC]], [[GCP Compute Engine]], [[GCP Google Kubernetes Engine]]
- Catégorie : [[Réseau]]
- [[00 Accueil]]
