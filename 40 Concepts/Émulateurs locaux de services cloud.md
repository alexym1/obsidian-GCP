---
type: concept
aliases: ["Émulateurs", "Azurite"]
verifie: 2026-11
---
## En bref
Un émulateur reproduit en local l'API d'un service cloud. Il permet de développer et de tester sans compte cloud, sans coût et sans risque pour les données réelles. Il ne reproduit pas toujours tous les comportements (droits, quotas, performances) : un test sur le vrai service reste nécessaire avant la production.

## Chez Google Cloud Platform
| Service | Émulateur |
|---|---|
| [[GCP Pub-Sub]], Firestore, Bigtable, Spanner | Émulateurs fournis avec `gcloud` (`gcloud beta emulators …`) |
| [[GCP Cloud Storage]] | Pas d'émulateur officiel ; projets communautaires (ex. fake-gcs-server) |

## Liens
- [[00 Accueil]]
