---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[Data et analytics]]"
modele: Serverless
doc: "https://cloud.google.com/pubsub/docs"
aliases: ["Pub/Sub", "Cloud Pub/Sub"]
verifie: 2026-11
---
## En bref
Messagerie asynchrone : des producteurs publient des messages dans un topic, des abonnements les distribuent aux consommateurs. Pub/Sub découple les systèmes et absorbe les pics.

## Cas d'usage
- Ingestion d'événements en flux vers Dataflow ou BigQuery
- Déclencher un traitement Cloud Run quand un événement survient
- Découpler une API de traitements longs

## Exemple
```bash
gcloud pubsub topics create evenements
gcloud pubsub subscriptions create evenements-sub --topic=evenements
gcloud pubsub topics publish evenements --message='{"id": 42}'
gcloud pubsub subscriptions pull evenements-sub --auto-ack
```

## Points d'attention
- Livraison « au moins une fois » : les consommateurs doivent tolérer les doublons
- Configurer un topic de lettres mortes pour les messages qui échouent en boucle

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
- Catégorie : [[Data et analytics]]
- Documentation : https://cloud.google.com/pubsub/docs
