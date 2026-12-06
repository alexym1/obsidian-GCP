---
type: concept
aliases: ["Modèles de service cloud", "IaaS", "PaaS", "SaaS", "Serverless"]
verifie: 2026-11
---
## En bref
Les services cloud se classent selon ce que le fournisseur gère à la place du client.
- **IaaS** (infrastructure) : machines, disques et réseaux virtuels. Le client gère système et applications. Exemple : [[GCP Compute Engine]].
- **PaaS** (plateforme) : un environnement prêt à l'emploi (base de données, cluster Kubernetes) dont le fournisseur gère l'exploitation. Exemple : [[GCP Cloud SQL]].
- **Serverless** : forme de PaaS où l'on ne fournit que le code ou l'image ; la mise à l'échelle est automatique, jusqu'à zéro, et la facturation suit l'usage. Exemple : [[GCP Cloud Run]].
- **SaaS** (logiciel) : une application complète utilisée telle quelle. Exemple : [[GCP Gemini Notebook]].

La propriété `modele` de chaque note Service reprend ce classement. Voir [[Modèle de responsabilité partagée]].

## Liens
- [[00 Accueil]]
