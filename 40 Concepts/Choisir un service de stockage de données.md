---
type: concept
aliases: ["Comparer les options de stockage", "Storage options", "Comparatif stockage et bases de données", "Storage and database services", "Arbre de décision stockage"]
services: ["[[GCP Cloud Storage]]", "[[GCP Cloud SQL]]", "[[GCP Spanner]]", "[[GCP Firestore]]", "[[GCP Bigtable]]", "[[GCP BigQuery]]"]
verifie: 2026-11
---
## En bref
Il n'existe pas de service de stockage universel : chacun est optimisé pour une forme de données et un mode d'accès. Le choix se fait en répondant à une suite de questions : les données sont-elles structurées, la charge de travail est-elle analytique ou transactionnelle, les données sont-elles relationnelles, puis quel besoin particulier s'ajoute (système de fichiers partagé, faible latence, HTAP, échelle mondiale, cache).

## Notions clés
- **Données structurées** : organisées selon un schéma (tables, documents, paires clé-valeur) et interrogeables champ par champ. Les données non structurées (images, vidéos, PDF, sauvegardes) se stockent comme des fichiers.
- **Transactionnel (OLTP)** : nombreuses petites lectures et écritures qui doivent rester cohérentes (commandes, comptes utilisateurs).
- **Analytique (OLAP)** : requêtes qui parcourent et agrègent de gros volumes (reporting, tableaux de bord).
- **HTAP** (Hybrid Transactional/Analytical Processing) : une même base sert à la fois les transactions et les analyses, sans copier les données vers un entrepôt.
- **NAS** (Network Attached Storage) : système de fichiers partagé, monté par plusieurs machines à travers le réseau.
- **Cache applicatif** : stockage clé-valeur en mémoire, placé devant une base pour accélérer les lectures fréquentes ; ce n'est pas la source de vérité des données.

## Chez Google Cloud Platform
### Les six familles de services
| Famille | Service | Idéal pour | Exemples d'usage |
|---|---|---|---|
| Objet | [[GCP Cloud Storage]] | Données binaires ou objets | Images, diffusion de médias, sauvegardes |
| Fichier | Filestore | Stockage en réseau partagé (NAS) | Charges de travail sensibles à la latence |
| Relationnel | [[GCP Cloud SQL]] | Frameworks web | CMS, e-commerce |
| Relationnel | [[GCP Spanner]] | SGBDR avec montée en charge, haute disponibilité, HTAP | Métadonnées utilisateurs, AdTech, FinTech, MarTech |
| Relationnel | AlloyDB | Traitement hybride transactionnel et analytique (HTAP), compatible PostgreSQL | Machine learning, IA générative |
| Non relationnel | [[GCP Firestore]] | Données hiérarchiques, applications mobiles et web | Profils utilisateurs, état d'une partie de jeu |
| Non relationnel | [[GCP Bigtable]] | Lectures et écritures intensives, événements | AdTech, finance, IoT |
| Entrepôt | [[GCP BigQuery]] | Entrepôt de données d'entreprise | Analyses, tableaux de bord |
| Cache | Memorystore | Redis et Memcached managés, sans tâches d'administration complexes | Haute disponibilité, bascule (failover), application des correctifs |

![[Services de stockage et bases de données GCP.png]]

### Capacités
| Service | Type | Idéal pour | Capacité | Taille maximale d'une unité |
|---|---|---|---|---|
| [[GCP Cloud Storage]] | Stockage d'objets | Fichiers (blobs) immuables de plus de 10 Mo | Pétaoctets | 5 To par objet |
| [[GCP Cloud SQL]] | Relationnel (SQL) | Base transactionnelle (OLTP) en SQL complet ; frameworks web et applications existantes | Jusqu'à 64 To | — |
| [[GCP Spanner]] | Relationnel distribué (SQL) | Base transactionnelle (OLTP) en SQL complet avec montée en charge horizontale | Pétaoctets | — |
| [[GCP Firestore]] | NoSQL documents | Montée en charge massive et prévisible, requêtes en temps réel et hors ligne | Téraoctets | 1 Mo par document (entité) |
| [[GCP Bigtable]] | NoSQL colonnes larges | Grands volumes d'objets structurés ; données analytiques avec beaucoup de lectures et d'écritures | Pétaoctets | 10 Mo par cellule, 100 Mo par ligne (recommandé) |

![[Comparatif des options de stockage GCP.png]]

## Comment choisir
Questions à se poser, dans l'ordre :
1. Les données sont-elles structurées ?
2. La charge de travail est-elle analytique ?
3. Les données sont-elles relationnelles ?
4. Quel besoin particulier départage les candidats : système de fichiers partagé, mises à jour fréquentes ou faible latence, HTAP, échelle mondiale, cache applicatif ?

| Structurées ? | Analytique ? | Relationnelles ? | Critère décisif | Service |
|---|---|---|---|---|
| Non | — | — | Système de fichiers partagé nécessaire | Filestore |
| Non | — | — | Pas de système de fichiers partagé | [[GCP Cloud Storage]] (puis choisir la classe de stockage ou activer Autoclass) |
| Oui | Oui | — | Mises à jour fréquentes et/ou faible latence | [[GCP Bigtable]] : NoSQL à haut débit |
| Oui | Oui | — | Analyses en lecture, peu de mises à jour | [[GCP BigQuery]] : entrepôt de données interrogé en SQL |
| Oui | Non | Oui | HTAP | AlloyDB |
| Oui | Non | Oui | Montée en charge mondiale | [[GCP Spanner]] |
| Oui | Non | Oui | Ni HTAP ni échelle mondiale | [[GCP Cloud SQL]] |
| Oui | Non | Non | Cache applicatif | Memorystore |
| Oui | Non | Non | Pas de cache : documents au schéma souple | [[GCP Firestore]] |

![[Arbre de décision - choisir un service de stockage de données.png]]

## À retenir
- Pour des fichiers : [[GCP Cloud Storage]] par défaut ; Filestore seulement si une application exige un système de fichiers partagé.
- Cloud Storage stocke des fichiers entiers et immuables : on remplace un objet, on ne le modifie pas partiellement.
- Cloud SQL, Spanner et AlloyDB offrent tous le SQL et les transactions : Cloud SQL pour une application classique, Spanner pour la montée en charge horizontale et mondiale (au prix d'un coût plancher plus élevé), AlloyDB quand une base PostgreSQL doit aussi servir des analyses (HTAP).
- Firestore et Bigtable sont NoSQL : on conçoit les données selon les requêtes prévues, sans jointures.
- Bigtable et BigQuery servent tous deux l'analytique : Bigtable pour des lectures et écritures massives par clé à faible latence, BigQuery pour des requêtes SQL d'agrégation sur de gros volumes, sans transactions.
- Bigtable n'offre pas de transactions sur plusieurs lignes. Il est longtemps resté sans SQL ; il accepte désormais des requêtes GoogleSQL, mais l'accès par clé de ligne reste son usage principal.
- Memorystore est un cache en mémoire placé devant une base, pas une base de référence.

## Liens
- Services : [[GCP Cloud Storage]], [[GCP Cloud SQL]], [[GCP Spanner]], [[GCP Firestore]], [[GCP Bigtable]], [[GCP BigQuery]]
- Catégories : [[Stockage]], [[Bases de données]], [[Data et analytics]]
- [[00 Accueil]]
