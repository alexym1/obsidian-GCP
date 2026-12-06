---
type: concept
aliases: ["Shared responsibility"]
verifie: 2026-11
---
## En bref
La sécurité d'une application cloud est partagée entre le fournisseur et le client. Le fournisseur sécurise toujours l'infrastructure physique ; plus le service est managé, plus il prend en charge de couches. Le client reste toujours responsable de ses données, de ses identités et des droits qu'il accorde.

## Qui gère quoi
| Couche | IaaS (VM) | PaaS / serverless | SaaS |
|---|---|---|---|
| Centres de données, matériel, réseau physique | Fournisseur | Fournisseur | Fournisseur |
| Système d'exploitation, correctifs | Client | Fournisseur | Fournisseur |
| Environnement d'exécution, mise à l'échelle | Client | Fournisseur | Fournisseur |
| Code applicatif | Client | Client | Fournisseur |
| Données, identités, droits d'accès | Client | Client | Client |

Voir [[IaaS, PaaS, SaaS et serverless]].

## Liens
- [[00 Accueil]]
