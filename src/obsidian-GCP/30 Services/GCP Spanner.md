---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Bases de données]]"
modele: PaaS
doc: "https://cloud.google.com/spanner/docs"
aliases: ["Spanner", "Cloud Spanner"]
verifie: 2026-11
---
## En bref
Base de données relationnelle distribuée à l'échelle mondiale, toujours disponible. Elle combine les transactions ACID et le SQL d'une base relationnelle avec la montée en charge horizontale d'une base NoSQL, en lecture comme en écriture. Elle sait aussi gérer des données clé-valeur, des graphes et de la recherche.

## Caractéristiques
- **Cohérence forte, même entre régions** : une horloge distribuée (TrueTime) garantit que chaque lecture voit la dernière mise à jour validée.
- **Deux dialectes SQL** : GoogleSQL (même syntaxe que [[GCP BigQuery]]) ou PostgreSQL (portabilité).
- **Montée en charge horizontale** : données découpées automatiquement (sharding), réplication synchrone ; on commence petit et on grandit sans refonte.
- **Disponibilité** jusqu'à 99,999 % ; configurations régionale, birégionale ou multirégionale.
- **Multimodèle** : Spanner Graph, recherche vectorielle, recherche plein texte, moteur en colonnes pour l'analytique sur données vivantes, requêtes fédérées avec BigQuery.
- **Capacité de calcul** en unités de traitement ou en nœuds (1 nœud = 1 000 unités de traitement), facturée par réplique.
- **Éditions** : Standard (configurations régionales), Enterprise (multimodèle et recherche avancée), Enterprise Plus (disponibilité et performances maximales).

## Cas d'usage
- Grand livre financier, banque en ligne : transactions fortement cohérentes et service toujours disponible
- Profils et droits d'utilisateurs à l'échelle mondiale (jeu vidéo, services financiers)
- Stock et commandes multicanal : une seule source de vérité
- Migration de bases MySQL ou Cassandra découpées à la main (sharding)
- Graphes de connaissance, recommandations, applications d'agents IA ancrées dans des données opérationnelles

## Exemple
```bash
gcloud spanner instances create spanner-dev \
  --config=regional-europe-west1 \
  --description="Spanner dev" \
  --processing-units=100
gcloud spanner databases create app-db --instance=spanner-dev
gcloud spanner databases execute-sql app-db --instance=spanner-dev \
  --sql="SELECT 1"
```

## Points d'attention
- Coût plancher plus élevé qu'une base [[GCP Cloud SQL]] : à réserver aux besoins d'échelle, de disponibilité ou de distribution mondiale
- Concevoir la clé primaire pour répartir les écritures : une clé croissante (horodatage, compteur) concentre la charge sur une seule partition
- Le dialecte (GoogleSQL ou PostgreSQL) se choisit à la création de la base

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
- Concept : [[Choisir un service de stockage de données]]
- Catégorie : [[Bases de données]]
- Voir aussi : [[GCP Cloud SQL]], [[GCP Firestore]], [[GCP Bigtable]]
- Documentation : https://cloud.google.com/spanner/docs
