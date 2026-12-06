---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Bases de données]]"
modele: Serverless
doc: "https://cloud.google.com/firestore/docs"
aliases: ["Firestore", "Cloud Firestore", "Datastore"]
verifie: 2026-11
---
## En bref
Base de données NoSQL orientée documents, serverless et entièrement managée, conçue pour les applications mobiles, web et serveur. Les données sont des documents (de type JSON) rangés dans des collections. Synchronisation en temps réel, mode hors ligne et réplication multirégionale sont intégrés.

## Caractéristiques
- **Serverless** : montée et descente en charge automatiques, sans sharding manuel ni fenêtre de maintenance ; on paie les lectures, écritures, suppressions, le stockage et le réseau.
- **Temps réel et hors ligne** : les SDK clients (iOS, Android, Web) reçoivent les mises à jour en direct et synchronisent automatiquement les modifications faites sans connexion.
- **Requêtes** : index, transactions ACID sur plusieurs documents, recherche vectorielle, plein texte et géospatiale.
- **Disponibilité** jusqu'à 99,999 %, avec réplication multirégionale et cohérence forte.
- **Sécurité** : IAM, Identity Platform ou Firebase Authentication, et règles de sécurité pour valider les accès depuis les clients.
- **Éditions** : Standard, et Enterprise qui ajoute la compatibilité MongoDB (pilotes et code MongoDB existants) et un moteur de requêtes avancé.
- **Compatibilité Datastore** : les applications Datastore existantes migrent sans changement cassant.
- **Niveau gratuit** quotidien (lectures, écritures, suppressions et 1 Go de stockage).

## Cas d'usage
- Backend d'application mobile ou web avec synchronisation en temps réel
- Jeu vidéo : profils de joueurs, inventaires, état de partie
- IA générative : stockage de vecteurs pour une architecture RAG
- Profils, préférences et personnalisation
- Gestion de contenus riches en métadonnées

## Exemple
```bash
gcloud firestore databases create --database=app-db \
  --location=eur3 --type=firestore-native
```
```python
from google.cloud import firestore

db = firestore.Client(database="app-db")
db.collection("utilisateurs").document("alice").set({"nom": "Alice", "langue": "fr"})
for doc in db.collection("utilisateurs").where("langue", "==", "fr").stream():
    print(doc.id, doc.to_dict())
```

## Points d'attention
- Modéliser les données selon les requêtes : pas de jointure, et les requêtes composées demandent des index
- Facturation à l'opération : une page qui lit beaucoup de documents à chaque affichage coûte vite cher
- L'emplacement de la base (région ou multirégion) est définitif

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
- Voir aussi : [[GCP Spanner]], [[GCP Bigtable]], [[GCP Cloud SQL]]
- Documentation : https://cloud.google.com/firestore/docs
