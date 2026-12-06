---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Stockage]]"
modele: PaaS
doc: "https://cloud.google.com/storage/docs"
aliases: ["Cloud Storage", "GCS", "Google Cloud Storage"]
verifie: 2026-11
---
## En bref
Stockage d'objets de Google Cloud : des fichiers (objets) rangés dans des buckets, accessibles par API, CLI ou URL signée. Quatre classes de stockage — Standard, Nearline, Coldline et Archive — arbitrent entre coût de stockage et coût d'accès, selon la fréquence à laquelle on lit les données. La propriété **Autoclass** d'un bucket peut faire ce choix automatiquement, objet par objet.

## Caractéristiques communes à toutes les classes
- **Stockage illimité**, sans taille minimale d'objet.
- **Accessibilité mondiale** et choix de l'emplacement : région, birégion ou multirégion.
- **Faible latence et haute durabilité** : durabilité annuelle de 99,999999999 % (« onze 9 ») ; même la classe Archive rend les données en quelques millisecondes, sans restauration hors ligne.
- **Expérience uniforme** : mêmes API, mêmes outils et mêmes commandes quelle que soit la classe.
- **Géoredondance** : en birégion ou multirégion, les données sont répliquées dans plusieurs emplacements géographiques.

![[Cloud Storage - caractéristiques communes.png]]

## Classes de stockage
| Classe | Nom API | Données typiques | Fréquence d'accès | Durée minimale de stockage | Frais de récupération |
|---|---|---|---|---|---|
| Standard | `STANDARD` | Données « chaudes », ou conservées peu de temps | Fréquente | Aucune | Non |
| Nearline | `NEARLINE` | Sauvegardes, contenus multimédias peu consultés | Environ une fois par mois | 30 jours | Oui |
| Coldline | `COLDLINE` | Reprise après sinistre | Environ une fois tous les 90 jours | 90 jours | Oui |
| Archive | `ARCHIVE` | Archivage légal, conservation à long terme | Moins d'une fois par an | 365 jours | Oui |

Plus la classe est froide, plus le stockage est bon marché et plus l'accès coûte cher. Un objet supprimé avant sa durée minimale est facturé comme s'il était resté jusqu'au bout.

![[Cloud Storage - classes de stockage.png]]

## Autoclass
Propriété d'un bucket qui déplace automatiquement chaque objet vers la classe la plus adaptée, selon son dernier accès. Utile quand on ne connaît pas à l'avance la fréquence de lecture des données.

**Fonctionnement**
- Tout nouvel objet commence en Standard ; la classe par défaut du bucket doit rester Standard.
- Sans accès pendant 30 jours, un objet passe en Nearline.
- **Classe terminale** :
  - Nearline (par défaut) : l'objet reste en Nearline jusqu'au prochain accès ;
  - Archive (en option) : l'objet continue de refroidir — Coldline après 90 jours sans accès, Archive après 365 jours.
- Lire les données d'un objet le remet en Standard ; lire ou modifier ses seules métadonnées ne change rien.
- Les objets de moins de 128 Kio restent toujours en Standard.

**Facturation**
- Frais de gestion d'Autoclass, et frais d'activation ponctuels sur un bucket existant.
- Pas de frais de récupération ni de suppression anticipée (hors frais d'activation).
- Les opérations sont facturées au tarif Standard.

**Activation et désactivation**
- Activable à la création du bucket ou sur un bucket existant ; dans ce cas, les objets repassent en Standard et le décompte de 30 jours repart de zéro.
- Une modification de configuration peut mettre jusqu'à un jour à s'appliquer.
- À la désactivation, les objets restent dans leur classe actuelle ; Autoclass ne peut pas être réactivé avant un jour.

```bash
# Créer un bucket avec Autoclass, classe terminale Archive
gcloud storage buckets create gs://<bucket> --location=europe-west1 \
  --enable-autoclass --autoclass-terminal-storage-class=ARCHIVE

# Activer Autoclass sur un bucket existant
gcloud storage buckets update gs://<bucket> \
  --default-storage-class=STANDARD --enable-autoclass

# Vérifier la configuration
gcloud storage buckets describe gs://<bucket> --format="default(autoclass)"
```

## Cas d'usage
- Data lake : fichiers bruts et préparés pour BigQuery, Dataflow ou l'entraînement de modèles
- Stocker les artefacts de modèles et les jeux de données versionnés
- Partager temporairement un fichier via une URL signée
- Sauvegardes (Nearline), reprise après sinistre (Coldline), archivage réglementaire (Archive)
- Données à la fréquence d'accès imprévisible : bucket avec Autoclass

## Exemple
```bash
gcloud storage buckets create gs://<bucket> --location=europe-west1
gcloud storage cp data.csv gs://<bucket>/raw/
gcloud storage ls gs://<bucket>/raw/

# Changer la classe d'un objet
gcloud storage objects update gs://<bucket>/raw/data.csv --storage-class=NEARLINE
```

## Points d'attention
- Le nom d'un bucket est unique au niveau mondial
- Les classes froides facturent une durée minimale de stockage et chaque lecture : une classe froide pour des données lues souvent coûte plus cher que Standard
- Les SLA de disponibilité sont plus élevés en Standard qu'en classes froides, et en multirégion qu'en région
- Autoclass et les règles de cycle de vie qui changent la classe des objets sont deux approches exclusives : choisir l'une ou l'autre
- gsutil est remplacé par `gcloud storage`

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
- Catégorie : [[Stockage]]
- Concept : [[Choisir un service de stockage de données]], [[Régions et zones de disponibilité]]
- Documentation : https://cloud.google.com/storage/docs
- Classes de stockage : https://cloud.google.com/storage/docs/storage-classes
- Autoclass : https://cloud.google.com/storage/docs/autoclass
