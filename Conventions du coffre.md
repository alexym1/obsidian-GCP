---
type: moc
---
# Conventions du coffre

## Principes
- **Un coffre = un fournisseur** : ce coffre ne décrit que [[Google Cloud Platform]] ; les autres fournisseurs n'y sont pas mentionnés.
- **Une note = un concept** : un fournisseur, un service, une catégorie, une notion ou une procédure.
- **Titre unique** : les services sont préfixés par « GCP » (« GCP Cloud Storage », « GCP Cloud Run »). Les anciens noms sont dans `aliases`.
- **Intemporelle** : écrire au présent ; la date de dernière vérification est dans la propriété `verifie`.
- **Service ≠ procédure** : une note *Service* explique ce qu'est le service, avec un exemple court ; une *Procédure* donne les étapes et commandes complètes, qui vieillissent plus vite.
- **Pas de donnée sensible** : aucune clé, aucun jeton, aucun identifiant de projet client. Utiliser des valeurs fictives : `<project_id>`, `<repository>`, `<bucket>`.

## Où va chaque note
| Type (`type`) | Dossier | Modèle |
|---|---|---|
| fournisseur | 10 A propos | Modèle - Fournisseur |
| categorie | 20 Catégories | Modèle - Catégorie |
| service | 30 Services | Modèle - Service |
| concept | 40 Concepts | Modèle - Concept |
| procedure | 50 Procédures | Modèle - Procédure |
| images, cartes, scripts | 60 Ressources | — |

## Propriétés d'une note Service
- `fournisseur`, `categorie` : liens vers les notes correspondantes ;
- `modele` : IaaS, PaaS, Serverless ou SaaS ;
- `doc` : lien vers la documentation officielle ;
- `verifie` : mois de la dernière vérification.

## Ajouter un service
1. Palette de commandes (Ctrl+P) → « Modèles : insérer un modèle » → *Modèle - Service*.
2. Renseigner les propriétés, puis ajouter le service dans le tableau de sa catégorie.

## Liens
- [[00 Accueil]]
