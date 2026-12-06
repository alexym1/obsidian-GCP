---
type: categorie
aliases: []
---
## En bref
Isoler et relier les ressources : réseaux privés, filtrage, accès sortant, load balancers et DNS.

## Services par besoin
| Besoin | Google Cloud Platform |
|---|---|
| Réseau privé | [[GCP VPC]] |
| Accès sortant (NAT) | Cloud NAT |
| Load balancer | Cloud Load Balancing (voir [[Choisir un load balancer]]) |
| DNS | Cloud DNS |
| Relier un réseau sur site ou un autre cloud | Cloud VPN, Cloud Interconnect, Peering (voir [[Connecter des réseaux à un VPC Google]]) |

Les services en lien ont leur propre note ; les autres sont cités pour situer l'offre.

## Comment choisir
- Mettre bases et services internes en réseau privé
- Planifier les plages d'adresses avant toute interconnexion (voir [[Adresses IP et réseaux VPC]])

## Services de la catégorie
```base
filters:
  and:
    - 'type == "service"'
    - categorie == this
    - not:
        - file.inFolder("90 Templates")
views:
  - type: table
    name: Services
    groupBy:
      property: fournisseur
      direction: ASC
    order:
      - file.name
      - modele
```

## Liens
- [[00 Accueil]]
