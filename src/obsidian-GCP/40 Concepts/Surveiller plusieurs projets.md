---
type: concept
aliases: ["Metrics scope", "Champ d'application des métriques", "Scoping project", "Projet de champ d'application", "Monitoring multi-projets"]
services: ["[[GCP Cloud Logging et Monitoring]]"]
verifie: 2026-12
---
## En bref
Quand une application ou une équipe s'étend sur plusieurs projets, on veut voir leurs métriques au même endroit : un seul tableau de bord, une seule série d'alertes. On désigne pour cela un projet « de supervision » qui a le droit de lire les métriques des autres.

## Pourquoi c'est important
- **Vue d'ensemble** : un incident qui touche plusieurs projets se lit sur un seul écran.
- **Alertes et tableaux de bord uniques** : pas de copie de la même configuration dans chaque projet.
- **Séparation des accès** : une équipe voit les métriques de ses projets sans avoir de droits sur leurs ressources.

## Chez Google Cloud Platform
| Terme | Sens |
|---|---|
| **Metrics scope** | Liste des projets dont un projet peut afficher et surveiller les métriques. Par défaut, il ne contient que le projet lui-même. |
| **Scoping project** (projet de champ d'application) | Projet qui porte un metrics scope et stocke la configuration : règles d'alerte, uptime checks, tableaux de bord, groupes, services et SLO. Chaque projet en est un pour lui-même. |
| **Projet surveillé** | Projet ajouté au metrics scope d'un autre projet. Ses métriques restent stockées chez lui. |

- Un metrics scope accepte officiellement jusqu'à **375 projets surveillés**.
- Un même projet peut figurer dans **plusieurs** metrics scopes.
- Le projet choisi dans le sélecteur de la console fait office de scoping project : ce qu'affiche Cloud Monitoring dépend donc du projet sélectionné.

### Droits
- **Modifier** un metrics scope : rôle `roles/monitoring.metricsScopesAdmin` (ou Monitoring Admin) sur le scoping project **et** sur chaque projet à ajouter.
- **Consulter** les métriques de tous les projets : rôle `roles/monitoring.viewer` sur le scoping project suffit.

### Bonnes pratiques
- Créer un **projet dédié et vide** comme scoping project : il ne contient aucune ressource, donc aucune métrique propre ne se mêle à celles des projets surveillés.
- Utiliser **plusieurs** scoping projects pour séparer les accès, par exemple un pour la production et un pour le hors-production, ou un par équipe.

### Et les journaux ?
Le metrics scope ne concerne que les **métriques** de Cloud Monitoring. Pour réunir les **journaux** de plusieurs projets, on utilise des sinks, notamment un sink agrégé vers un projet central (voir [[Exporter des journaux]]).

## Exemple
```bash
# Ajouter <projet_surveille> au metrics scope de <projet_supervision>
gcloud beta monitoring metrics-scopes create projects/<projet_surveille> \
  --project=<projet_supervision>

# Lister les metrics scopes qui contiennent un projet
gcloud beta monitoring metrics-scopes list projects/<projet_surveille>
```

## À retenir
- Metrics scope = projets dont un scoping project lit les métriques ; par défaut, lui seul.
- Le scoping project stocke alertes, tableaux de bord et uptime checks ; les métriques restent dans chaque projet.
- Bonne pratique : scoping project dédié, sans ressources.
- Monitoring Viewer sur le scoping project suffit pour tout voir.
- Les journaux ne suivent pas : ils se centralisent par des sinks.

## Liens
- Services : [[GCP Cloud Logging et Monitoring]], [[GCP Cloud Observability]]
- Concepts : [[Exporter des journaux]], [[Organisation des ressources]]
- Catégorie : [[Observabilité]]
- [[00 Accueil]]
