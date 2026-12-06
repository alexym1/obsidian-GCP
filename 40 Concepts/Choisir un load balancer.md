---
type: concept
aliases: ["Équilibreur de charge", "Équilibrage de charge", "Cloud Load Balancing", "Application Load Balancer", "Network Load Balancer"]
services: ["[[GCP VPC]]", "[[GCP Compute Engine]]", "[[GCP Google Kubernetes Engine]]", "[[GCP Cloud Run]]"]
verifie: 2026-11
---
## En bref
Un load balancer expose une adresse IP unique et répartit le trafic entrant entre plusieurs instances d'une application (backends). Il ne transmet le trafic qu'aux backends en bonne santé (health checks) et absorbe la montée en charge sans que les clients voient de changement.

## Pourquoi c'est important
- **Disponibilité** : si une VM, une zone ou une région tombe, le trafic part vers les backends sains.
- **Scalabilité** : couplé à l'autoscaling des groupes d'instances, il suit la demande.
- **Point d'entrée unique** : une seule IP ou un seul nom DNS pour les clients, quelle que soit l'architecture derrière.
- **Sécurité** : terminaison TLS, et sur les load balancers externes, protection contre les attaques web et DDoS avec Cloud Armor.

## Chez Google Cloud Platform
Cloud Load Balancing est un service entièrement géré, logiciel : pas d'équipement à provisionner ni à préchauffer. Il propose deux familles :

| Famille | Couche OSI | Protocoles | Fonctionnement |
|---|---|---|---|
| **Application Load Balancer** | 7 (application) | HTTP, HTTPS | Proxy : route selon l'hôte, le chemin ou les en-têtes de la requête |
| **Network Load Balancer** | 4 (transport) | TCP, UDP, autres protocoles IP | Proxy ou passthrough |

### Trois axes de classement
- **Externe ou interne** : un load balancer *externe* reçoit le trafic d'internet ; un load balancer *interne* reçoit le trafic issu du VPC ou de réseaux qui y sont reliés (voir [[Connecter des réseaux à un VPC Google]]).
- **Global ou régional** : un load balancer *global* expose une IP anycast unique et répartit vers des backends dans plusieurs régions ; un load balancer *régional* n'utilise que des backends d'une seule région, utile pour des exigences de localisation des données.
- **Proxy ou passthrough** (Network Load Balancer) :
  - *Proxy* : le load balancer termine la connexion du client et en ouvre une nouvelle vers le backend.
  - *Passthrough* : les paquets arrivent au backend sans être modifiés, avec l'adresse IP source du client ; le backend répond directement au client.

### Les modes de déploiement
| Load balancer | Famille | Externe / interne | Portée |
|---|---|---|---|
| Global external Application Load Balancer | Application | Externe | Globale |
| Regional external Application Load Balancer | Application | Externe | Régionale |
| Regional internal Application Load Balancer | Application | Interne | Régionale |
| External proxy Network Load Balancer | Network (proxy) | Externe | Globale |
| Regional external proxy Network Load Balancer | Network (proxy) | Externe | Régionale |
| Regional internal proxy Network Load Balancer | Network (proxy) | Interne | Régionale |
| Regional external passthrough Network Load Balancer | Network (passthrough) | Externe | Régionale |
| Regional internal passthrough Network Load Balancer | Network (passthrough) | Interne | Régionale |

![[Cloud Load Balancing - modes de déploiement.png]]

La documentation cite aussi deux variantes absentes du schéma :
- **Cross-region internal** (Application et proxy Network) : load balancer interne dont les backends sont répartis dans plusieurs régions. Seuls les load balancers externes peuvent être globaux ; en interne, le multirégion passe par ce mode.
- **Classic** (Application et proxy Network externes) : ancienne génération des load balancers externes globaux.

### Backends
- Groupes d'instances [[GCP Compute Engine]] (gérés ou non), pods [[GCP Google Kubernetes Engine]] via des groupes de points de terminaison réseau (NEG).
- Services serverless comme [[GCP Cloud Run]] via des NEG serverless, sur les Application Load Balancers.
- Buckets [[GCP Cloud Storage]] pour servir du contenu statique, sur les Application Load Balancers externes.

## Comment choisir
1. **Le trafic est-il HTTP(S) ?** Oui → Application Load Balancer. Non (TCP, UDP, autre protocole IP) → Network Load Balancer.
2. **Les clients sont-ils sur internet ou dans le réseau privé ?** → externe ou interne.
3. **Network Load Balancer : proxy ou passthrough ?**
   - Passthrough pour conserver l'IP source du client, pour UDP ou d'autres protocoles IP, ou pour que le backend réponde directement.
   - Proxy pour décharger le TLS sur le load balancer ou répartir vers plusieurs régions.
4. **Les backends sont-ils dans plusieurs régions ?** Oui → global (externe) ou cross-region (interne). Non, ou contrainte de localisation des données → régional.

## À retenir
- Deux familles : Application Load Balancer (couche 7, HTTP/HTTPS) et Network Load Balancer (couche 4, TCP/UDP/autres).
- Externe = trafic internet ; interne = trafic du VPC et des réseaux reliés.
- Global = une IP anycast, des backends dans plusieurs régions, réservé à l'externe ; en interne, le multirégion passe par le mode cross-region.
- Passthrough conserve l'IP source du client et ne termine pas la connexion ; il est toujours régional.
- Cloud CDN se branche sur l'Application Load Balancer externe global ; Cloud Armor protège les load balancers externes.

## Liens
- Services : [[GCP VPC]], [[GCP Compute Engine]], [[GCP Google Kubernetes Engine]], [[GCP Cloud Run]], [[GCP Cloud Storage]]
- Concepts : [[Connecter des réseaux à un VPC Google]], [[Régions et zones de disponibilité]], [[Adresses IP et réseaux VPC]]
- Catégorie : [[Réseau]]
- [[00 Accueil]]
