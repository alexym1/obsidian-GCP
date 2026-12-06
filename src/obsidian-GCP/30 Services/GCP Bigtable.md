---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Bases de données]]"
modele: PaaS
doc: "https://cloud.google.com/bigtable/docs"
aliases: ["Bigtable", "Cloud Bigtable"]
verifie: 2026-11
---
## En bref
Base de données NoSQL « orientée colonnes larges » pour de très gros volumes et un débit élevé à faible latence. C'est une table clé-valeur creuse et triée : chaque ligne est identifiée par une clé de ligne, et les colonnes sont regroupées en familles de colonnes.

## Modèle de données
- **Clé de ligne** : seul index de la table ; les lignes sont triées par clé.
- **Familles de colonnes** : regroupent des colonnes liées ; une colonne est identifiée par sa famille et un qualificatif.
- **Cellules horodatées** : chaque intersection ligne-colonne peut contenir plusieurs versions d'une valeur.
- **Table creuse** : une colonne vide n'occupe aucun espace.

## Caractéristiques
- **Débit proportionnel au nombre de nœuds** : on redimensionne un cluster sans interruption ; l'autoscaling ajuste les nœuds selon l'utilisation du CPU.
- **Rééquilibrage automatique** des données entre les nœuds.
- **Réplication** : ajouter un second cluster à une instance active la réplication ; cohérence à terme par défaut en multicluster, cohérence forte sur un seul cluster.
- **Compatible avec l'API Apache HBase** (Java) et l'écosystème open source.
- **Requêtes SQL** possibles (GoogleSQL pour Bigtable), en plus de l'accès par clé.

## Cas d'usage
- Séries temporelles et données IoT (capteurs, télémétrie)
- Données financières et marketing à très gros volume
- Traitements par lots et analytique en flux
- Applications de machine learning qui lisent des caractéristiques à faible latence

## Exemple
```bash
gcloud bigtable instances create bt-dev \
  --display-name="Bigtable dev" \
  --cluster-config=id=bt-dev-c1,zone=europe-west1-b,nodes=1
cbt -project <project_id> -instance bt-dev createtable mesures
cbt -project <project_id> -instance bt-dev createfamily mesures capteur
cbt -project <project_id> -instance bt-dev set mesures paris#20261121 capteur:temp=12.5
cbt -project <project_id> -instance bt-dev read mesures prefix=paris#
```

## Points d'attention
- **La clé de ligne fait tout** : une clé séquentielle (horodatage en tête) concentre les écritures sur un seul nœud (« hotspot ») ; préfixer par un identifiant (`ville#horodatage`) répartit la charge tout en gardant groupées les données lues ensemble
- Pas de jointures ni d'index secondaires : concevoir la table pour les requêtes prévues
- Facturé au nœud provisionné même sans trafic : peu adapté aux petits volumes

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
- Voir aussi : [[GCP Spanner]], [[GCP Firestore]], [[GCP BigQuery]]
- Documentation : https://cloud.google.com/bigtable/docs
