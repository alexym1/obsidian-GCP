---
type: concept
aliases: ["Identités applicatives", "Service account", "Identité managée"]
verifie: 2026-11
---
## En bref
Une application ou un pipeline ne doit pas utiliser le compte d'une personne : il lui faut sa propre identité, avec des droits limités à ce dont il a besoin. Le risque principal vient des secrets longue durée (clés, mots de passe) qui fuient ; les fournisseurs proposent des mécanismes sans secret.

## Chez Google Cloud Platform
| | Google Cloud Platform |
|---|---|
| Identité applicative | Compte de service |
| Sans secret depuis le cloud | Compte de service attaché à la ressource |
| Sans secret depuis l'extérieur (CI) | Workload Identity Federation |
| Depuis un poste de développeur | Impersonation du compte de service |
| Avec secret (à éviter) | Clé JSON |

## Bonnes pratiques
- Une identité par application et par environnement.
- Rôles précis, au plus petit périmètre.
- Si une clé est inévitable : durée courte, stockage dans un coffre à secrets, révocation immédiate en cas d'exposition.

Voir [[S'authentifier sur GCP par impersonation d'un compte de service]] et [[GCP IAM et comptes de service]].

## Liens
- [[00 Accueil]]
