---
type: concept
aliases: ["Sinks", "Log sinks", "Routage des journaux", "Exporter les logs", "Export de journaux", "Sink agrégé", "Aggregated sink"]
services: ["[[GCP Cloud Logging et Monitoring]]", "[[GCP BigQuery]]", "[[GCP Cloud Storage]]", "[[GCP Pub-Sub]]"]
verifie: 2026-12
---
## En bref
Exporter des journaux, c'est les envoyer ailleurs que dans le stockage par défaut de l'outil de journalisation : pour les garder plus longtemps, les analyser en SQL, les transmettre à un outil tiers (SIEM) ou les centraliser entre plusieurs projets. L'export se règle par des **règles de routage** : un filtre choisit les entrées, une destination les reçoit.

## Pourquoi c'est important
- **Conservation** : la rétention par défaut est courte (30 jours) ; la conformité impose souvent des années.
- **Analyse** : croiser les journaux avec d'autres données, en SQL.
- **Intégration** : alimenter un outil de sécurité ou de supervision externe en temps réel.
- **Centralisation** : réunir les journaux de toute une organisation dans un seul projet, géré par une équipe sécurité.

## Chez Google Cloud Platform
Chaque entrée passe par le **Log Router**, qui la compare aux **sinks** du projet. Un sink réunit :
- un **filtre d'inclusion** : les entrées à router (tout, si vide) ;
- jusqu'à 50 **filtres d'exclusion** : les entrées à écarter, éventuellement un échantillon seulement (fonction `sample`) ;
- une **destination**.

Chaque projet a deux sinks d'office, vers les buckets `_Required` et `_Default` (voir [[GCP Cloud Logging et Monitoring]]). On en ajoute d'autres pour exporter.

### Destinations
| Destination | Usage typique | Rôle à donner au compte du sink |
|---|---|---|
| Bucket [[GCP Cloud Storage]] | Archivage long et peu coûteux (fichiers JSON), conformité | `roles/storage.objectCreator` |
| Dataset [[GCP BigQuery]] | Analyse SQL, croisement avec d'autres données | `roles/bigquery.dataEditor` |
| Topic [[GCP Pub-Sub]] | Diffusion en continu vers un outil tiers (Splunk, SIEM) ou un traitement maison | `roles/pubsub.publisher` |
| Bucket de journaux (autre projet ou autre région) | Centraliser, régler la rétention (1 à 3 650 jours), interroger avec Log Analytics | `roles/logging.bucketWriter` |
| Autre projet Google Cloud | Laisser les sinks de ce projet router à leur tour (un seul rebond) | `roles/logging.logWriter` |

### Compte de service du sink (writer identity)
À la création d'un sink vers une autre ressource, Cloud Logging indique un compte de service (`writerIdentity`). Il faut lui accorder le rôle d'écriture sur la destination, sinon rien n'arrive. Un sink vers un bucket de journaux du même projet n'en a pas besoin.

### Sinks agrégés
Créés au niveau d'un **dossier** ou de l'**organisation** avec l'option `--include-children`, ils collectent les journaux de toutes les ressources enfants (voir [[Organisation des ressources]]).
- **Non interceptant** (par défaut) : les journaux sont copiés vers la destination et continuent vers les sinks des projets enfants.
- **Interceptant** (`--intercept-children`) : les journaux ne descendent plus vers les sinks des projets enfants (sauf `_Required`) ; la destination doit être un projet.

## Comment choisir
1. **Garder longtemps à faible coût, sans requêtes fréquentes ?** → Cloud Storage (avec classes de stockage froides et règles de cycle de vie).
2. **Analyser en SQL ?** → BigQuery, ou un bucket de journaux avec Log Analytics si l'on veut rester dans Cloud Logging.
3. **Traiter en temps réel ou alimenter un outil tiers ?** → Pub/Sub.
4. **Plusieurs projets à couvrir ?** → sink agrégé au niveau du dossier ou de l'organisation, vers un projet central.

## Exemple
```bash
# Exporter les journaux d'audit du projet vers un dataset BigQuery
gcloud logging sinks create audit-vers-bq \
  bigquery.googleapis.com/projects/<project_id>/datasets/<dataset> \
  --log-filter='logName:"cloudaudit.googleapis.com"'

# Puis donner au compte indiqué par writerIdentity le droit d'écrire
gcloud projects add-iam-policy-binding <project_id> \
  --member="serviceAccount:<writer_identity>" \
  --role="roles/bigquery.dataEditor"
```

## À retenir
- Log Router → sink = filtre d'inclusion + exclusions + destination.
- Quatre destinations d'export : Cloud Storage (archivage), BigQuery (analyse SQL), Pub/Sub (temps réel, tiers), bucket de journaux ; plus le rebond vers un autre projet.
- Penser à donner les droits d'écriture au compte `writerIdentity` du sink.
- Un sink n'exporte que les entrées reçues après sa création, jamais l'historique.
- Sink agrégé (`--include-children`) au niveau dossier ou organisation pour centraliser.

## Liens
- Services : [[GCP Cloud Logging et Monitoring]], [[GCP BigQuery]], [[GCP Cloud Storage]], [[GCP Pub-Sub]]
- Concepts : [[Surveiller plusieurs projets]], [[Organisation des ressources]], [[Comptes de service et identités applicatives]]
- Catégorie : [[Observabilité]]
- [[00 Accueil]]
