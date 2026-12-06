---
type: concept
aliases: ["Adresses IP GCP", "Réseaux VPC", "Sous-réseaux", "Subnets", "Plages CIDR", "IP interne", "IP externe"]
services: ["[[GCP VPC]]", "[[GCP Compute Engine]]"]
verifie: 2026-11
---
## En bref
Un **réseau** isole des systèmes : deux machines du même réseau se parlent en adresses IP internes (privées), deux machines de réseaux différents doivent passer par des adresses IP externes (publiques) ou par une interconnexion. Un réseau est découpé en **sous-réseaux**, chacun défini par une plage d'adresses au format CIDR (par exemple `10.10.0.0/26`).

## Chez Google Cloud Platform
| | Google Cloud Platform |
|---|---|
| Portée d'un réseau VPC | Globale : un seul réseau couvre toutes les régions |
| Portée d'un sous-réseau | Régionale : il couvre toutes les zones de sa région |
| Rattachement | Un réseau appartient à un projet ; un projet peut contenir plusieurs réseaux |
| Communication dans un même réseau | IP internes, même entre régions différentes |
| Communication entre réseaux distincts | IP externes, même dans la même région (sauf peering VPC, VPN ou Interconnect) |
| Modes de réseau | Par défaut, automatique (*auto mode*) ou personnalisé (*custom mode*) |
| Adresses réservées par sous-réseau | 4 : adresse réseau, passerelle par défaut, avant-dernière et dernière (diffusion) |
| Extension d'un sous-réseau | Possible sans recréer les VMs ; réduction impossible |

### Les réseaux isolent les systèmes
- La frontière d'isolation est le **réseau**, pas la région.
- A (us-east1) et B (europe-west1) sont dans le même réseau : ils communiquent en IP internes malgré la distance.
- C et D sont dans la même région (us-east1) mais dans deux réseaux différents : ils doivent passer par leurs IP externes, donc par internet.
- Pour les relier en privé, il faut une interconnexion (voir [[Connecter des réseaux à un VPC Google]]).

![[Réseaux VPC - isolation des systèmes.png]]

### Le VPC est global
- Un réseau VPC n'est pas attaché à une région : il contient des sous-réseaux dans autant de régions que nécessaire.
- Exemple : un sous-réseau `10.10.0.0/26` en us-west1 et un sous-réseau `10.50.0.0/26` en us-east1, dans le même VPC. Leurs VMs se joignent directement en IP internes, sur le réseau mondial de Google.
- Une seule passerelle VPN suffit pour relier un réseau sur site à tous les sous-réseaux du VPC, quelle que soit leur région.

![[Réseaux VPC - VPC global.png]]

### Les sous-réseaux traversent les zones
- Un sous-réseau est régional : deux VMs dans des zones différentes (Zone A, Zone B) peuvent partager le même sous-réseau et des adresses contiguës.
- Une seule règle de pare-feu peut s'appliquer aux deux VMs.
- Les premières adresses de la plage sont réservées : dans `10.0.0.0/…`, `10.0.0.0` est l'adresse du réseau et `10.0.0.1` la passerelle ; les VMs reçoivent `10.0.0.2`, `10.0.0.3`, etc. Les deux dernières adresses de la plage sont aussi réservées.
- Conséquence : un sous-réseau `/29` (8 adresses) n'offre que 4 adresses utilisables.

![[Réseaux VPC - sous-réseaux multi-zones.png]]

### Étendre un sous-réseau sans recréer les instances
- La plage d'un sous-réseau ne peut pas chevaucher celle d'un autre sous-réseau du même réseau (ni des réseaux appairés).
- Elle doit être un bloc CIDR valide et unique, inclus dans les plages d'adresses autorisées (plages privées RFC 1918 notamment).
- On peut **agrandir** une plage (réduire le préfixe, par exemple `/24` → `/23`), jamais la **réduire**.
- En mode automatique, chaque sous-réseau est créé en `/20` et peut être étendu jusqu'en `/16`.
- Éviter les sous-réseaux trop larges : ils augmentent le risque de chevauchement le jour où l'on interconnecte d'autres réseaux. Mieux vaut démarrer petit et étendre au besoin.

![[Réseaux VPC - extension des sous-réseaux.png]]

```bash
# Étendre un sous-réseau de /26 à /24 (opération irréversible)
gcloud compute networks subnets expand-ip-range subnet-ew1 \
  --region=europe-west1 --prefix-length=24
```

### Adresses internes et externes d'une VM
| | IP interne | IP externe |
|---|---|---|
| Attribution | Toujours, depuis la plage du sous-réseau | Optionnelle |
| Visible par le système de la VM | Oui | Non : traduite par le VPC (NAT 1:1) |
| Éphémère | Par défaut, libérée à la suppression de la VM | Par défaut, change à chaque arrêt/redémarrage |
| Statique (réservée) | Possible | Possible ; facturée lorsqu'elle est réservée mais inutilisée |
| Résolution DNS | Nom de la VM résolu par le DNS interne du VPC | Via un DNS public (Cloud DNS par exemple) |

## Comment choisir le mode de réseau
- **Par défaut** : créé avec chaque projet, un sous-réseau par région et des règles de pare-feu ouvertes ; pratique pour tester, à éviter en production.
- **Automatique** : un sous-réseau `/20` par région, plages prédéfinies dans `10.128.0.0/9` ; simple, mais toutes les plages sont identiques d'un projet à l'autre, donc incompatibles pour une interconnexion.
- **Personnalisé** : on crée seulement les sous-réseaux voulus avec ses propres plages ; recommandé en production. Un réseau automatique peut être converti en personnalisé, pas l'inverse.

## À retenir
- Le réseau isole, pas la région : même réseau → IP internes ; réseaux différents → IP externes ou interconnexion.
- Réseau VPC global, sous-réseaux régionaux, VMs zonales.
- 4 adresses réservées par sous-réseau.
- Un sous-réseau s'étend sans interruption mais ne se réduit jamais : planifier les plages CIDR dès le départ et éviter les chevauchements.
- Une IP externe statique non utilisée est facturée.

## Liens
- Services : [[GCP VPC]], [[GCP Compute Engine]]
- Concepts : [[Régions et zones de disponibilité]], [[Connecter des réseaux à un VPC Google]]
- Catégorie : [[Réseau]]
- [[00 Accueil]]
