---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Observabilité]]"
modele: Serverless
doc: "https://docs.cloud.google.com/logging/docs"
aliases: ["Cloud Logging", "Cloud Monitoring", "Log Router", "Logs Explorer", "Explorateur de journaux", "Métriques basées sur les journaux", "Uptime checks"]
verifie: 2026-12
---
## En bref
Les deux piliers de [[GCP Cloud Observability]], activés par défaut dans chaque projet. **Cloud Logging** collecte, stocke, route et analyse les journaux de tous les services. **Cloud Monitoring** collecte les métriques, construit des tableaux de bord, déclenche des alertes, teste la disponibilité des services et suit les objectifs de niveau de service (SLO).

## Cloud Logging
### Parcours d'une entrée de journal
1. Une entrée arrive par l'API Cloud Logging : journaux de plateforme des services Google Cloud, journaux d'audit, journaux applicatifs (sortie standard sur [[GCP Cloud Run]] et [[GCP Google Kubernetes Engine]], Ops Agent sur [[GCP Compute Engine]], bibliothèques clientes).
2. Le **Log Router** compare l'entrée aux filtres de chaque **sink** du projet.
3. Chaque sink envoie les entrées retenues vers sa destination : un bucket de journaux, ou un export (voir [[Exporter des journaux]]).

### Les buckets créés d'office
| Bucket | Contenu | Rétention |
|---|---|---|
| `_Required` | Journaux d'audit Admin Activity, System Event, Access Transparency | 400 jours, non modifiable ; sink impossible à désactiver ou supprimer |
| `_Default` | Tout le reste, sauf exclusions | 30 jours par défaut, réglable de 1 à 3 650 jours dans un projet ; sink modifiable ou désactivable, pas supprimable |

### Journaux d'audit (Cloud Audit Logs)
| Type | Contenu | Activé |
|---|---|---|
| Admin Activity | Modifications de configuration ou de métadonnées (qui a créé, supprimé, modifié quoi) | Toujours, gratuit |
| System Event | Actions de Google Cloud sur les ressources (ex. migration à chaud d'une VM) | Toujours, gratuit |
| Data Access | Lecture de configuration et lecture/écriture de données utilisateur | Désactivé par défaut (sauf BigQuery) ; volumineux et facturé |
| Policy Denied | Accès refusés par une règle de sécurité | Par défaut ; exclusion possible |

### Consulter et analyser
- **Explorateur de journaux** (Logs Explorer) : recherche avec le langage de requête Logging (`resource.type`, `severity`, `logName`, `jsonPayload.<champ>`…).
- **Log Analytics** : requêtes SQL sur les buckets de journaux mis à niveau, adossées à [[GCP BigQuery]].

### Métriques basées sur les journaux
Transforment des entrées de journal en métriques Cloud Monitoring, pour tracer des graphiques ou alerter.

| Type | Mesure | Exemple |
|---|---|---|
| Compteur (counter) | Nombre d'entrées qui correspondent à un filtre | Nombre d'erreurs 500 par minute |
| Distribution | Valeurs numériques extraites des entrées, rangées en histogramme | Latence lue dans un champ du journal |

- Les métriques **système** (prédéfinies) suivent l'usage de Logging lui-même ; les métriques **définies par l'utilisateur** sont des compteurs ou des distributions.
- Des étiquettes extraites des entrées ajoutent des dimensions ; chaque combinaison de valeurs crée une série temporelle.
- **Pas d'effet rétroactif** : une nouvelle métrique ne compte que les entrées reçues après sa création.
- Facturées comme des métriques personnalisées Cloud Monitoring.

## Cloud Monitoring
### Sources de métriques
- **Services Google Cloud** : métriques collectées automatiquement, sans agent (CPU d'une VM, requêtes d'un Cloud Run…).
- **Ops Agent** sur les VM [[GCP Compute Engine]] : nécessaire pour la mémoire, l'espace disque utilisé, les métriques et journaux d'applications tierces (Apache, Nginx, MySQL…).
- **Métriques personnalisées** : envoyées par l'application (API, OpenTelemetry) ou issues des journaux.
- **Plusieurs projets** : un projet peut afficher les métriques d'autres projets grâce à son *metrics scope* (voir [[Surveiller plusieurs projets]]).

### Visualiser
- **Explorateur de métriques** (Metrics Explorer) : graphique ponctuel d'une métrique, avec filtres et agrégations, ou requête PromQL.
- **Tableaux de bord** : prédéfinis pour chaque service utilisé, ou personnalisés (graphiques, tableaux, journaux, texte).

### Alerter
Une **règle d'alerte** (alerting policy) réunit :
- une ou plusieurs **conditions** : seuil sur une métrique, absence de données, requête PromQL, ou correspondance dans les journaux (alerte basée sur les journaux) ;
- des **canaux de notification** : e-mail, SMS, application mobile, Slack, PagerDuty, webhook, [[GCP Pub-Sub]] ;
- une **documentation** jointe à la notification : quoi vérifier, qui contacter.

Quand une condition est remplie, Monitoring ouvre un **incident** et notifie ; l'incident se ferme quand la condition ne l'est plus.

### Tester la disponibilité (uptime checks)
Requêtes HTTP, HTTPS ou TCP envoyées depuis plusieurs régions du monde vers une URL, une VM, un load balancer ou un service. Une règle d'alerte associée prévient quand le service ne répond plus.

### Service Monitoring et SLO
- **SLI** (indicateur) : ce que l'on mesure, ex. part des requêtes servies en moins de 300 ms.
- **SLO** (objectif) : la cible sur une période, ex. 99,5 % sur 28 jours glissants.
- **Budget d'erreur** : la part d'échecs tolérée par le SLO (ici 0,5 %).
- Alerter sur le **taux de consommation** du budget (burn rate) plutôt que sur chaque erreur.

## Cas d'usage
- Retrouver les erreurs d'un service Cloud Run
- Compter les erreurs d'une API dans une métrique basée sur les journaux et alerter au-delà d'un seuil
- Vérifier toutes les minutes qu'un site répond, depuis plusieurs régions
- Exporter les journaux d'audit vers BigQuery ou Cloud Storage pour l'analyse ou la conformité
- Suivre depuis un seul projet les VM et services de tous les projets d'une équipe

## Exemple
```bash
# Lire les erreurs Cloud Run des dernières 24 h
gcloud logging read \
  'resource.type="cloud_run_revision" AND severity>=ERROR' \
  --limit=20 --freshness=1d

# Créer une métrique compteur à partir de ces erreurs
gcloud logging metrics create erreurs_cloud_run \
  --description="Erreurs des services Cloud Run" \
  --log-filter='resource.type="cloud_run_revision" AND severity>=ERROR'
```

## Points d'attention
- Le volume de journaux ingéré est facturé au-delà d'un quota gratuit : exclure les journaux verbeux (filtres d'exclusion sur le sink `_Default`)
- Écrire des journaux structurés (JSON) pour pouvoir les filtrer et en extraire des métriques
- Les journaux d'audit Data Access sont désactivés par défaut : les activer seulement là où c'est nécessaire, car ils sont volumineux
- Pas de mémoire ni de disque utilisé d'une VM sans l'Ops Agent
- Une métrique basée sur les journaux ou un sink ne traite que les entrées reçues après sa création

## À retenir
- Log Router → sinks → buckets (`_Required` 400 jours fixe, `_Default` 30 jours réglable) ou exports.
- Admin Activity et System Event : toujours actifs et gratuits ; Data Access : à activer.
- Métrique basée sur les journaux = compteur ou distribution, non rétroactive.
- Règle d'alerte = conditions + canaux de notification + documentation.
- Uptime check = test HTTP/HTTPS/TCP depuis plusieurs régions.
- SLI → SLO → budget d'erreur ; alerter sur le burn rate.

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
- Catégorie : [[Observabilité]]
- Concepts : [[Exporter des journaux]], [[Surveiller plusieurs projets]]
- Voir aussi : [[GCP Cloud Observability]], [[GCP BigQuery]], [[GCP Cloud Storage]], [[GCP Pub-Sub]]
- Documentation : https://docs.cloud.google.com/logging/docs et https://docs.cloud.google.com/monitoring/docs
