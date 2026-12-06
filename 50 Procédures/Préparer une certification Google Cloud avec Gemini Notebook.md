---
type: procedure
fournisseur: "[[Google Cloud Platform]]"
services: ["[[GCP Gemini Notebook]]"]
source: "https://www.skills.google/paths/11/course_templates/77/html_bundles/642126"
verifie: 2026-11
---
## Objectif
Créer dans Gemini Notebook un carnet de révision pour une certification Google Cloud, alimenté par le guide d'examen, les cours du parcours et des recherches web, puis en tirer des notes et un glossaire. L'exemple utilisé est la certification **Associate Cloud Engineer** (ACE).

## Prérequis
- Un compte Google
- Le guide d'examen de la certification, téléchargé sur le poste : [associate_cloud_engineer_exam_guide_english.pdf](https://services.google.com/fh/files/misc/associate_cloud_engineer_exam_guide_english.pdf)

## Étapes

### 1. Créer le carnet
1. Aller sur [notebooklm.google.com](https://notebooklm.google.com/) (l'ancienne adresse redirige vers Gemini Notebook) et se connecter si besoin.
2. Cliquer sur **+ New notebook**.
3. Cliquer sur le titre *Untitled notebook* et le renommer `Associate Cloud Engineer Study Guide`. Un titre explicite aide à s'y retrouver quand on a plusieurs carnets.

### 2. Comprendre les types de sources
Un carnet accepte comme sources :
- des fichiers téléversés ;
- des sites web ;
- des fichiers Google Drive (synchronisés automatiquement après l'import) ;
- du texte collé directement.

### 3. Ajouter un fichier
1. Dans le panneau **Sources**, cliquer sur **+ Add sources**.
2. Choisir **Upload files**.
3. Sélectionner le fichier `associate_cloud_engineer_exam_guide_english.pdf` téléchargé, puis **Open**.

### 4. Ajouter des sites web
Les sites et fichiers publics (sans paywall) s'ajoutent directement par leur URL. Pour une vidéo YouTube, seule la transcription est utilisée.
1. Dans le panneau **Sources**, cliquer sur **+ Add sources**.
2. Choisir **Websites** : une zone de texte *Paste any links* s'ouvre.
3. Coller l'URL du parcours ACE : `https://www.skills.google/paths/11`.
4. (Facultatif) Coller aussi les URL de chaque cours du parcours :
```text
https://www.skills.google/paths/11/course_templates/77
https://www.skills.google/paths/11/course_templates/60
https://www.skills.google/paths/11/course_templates/50
https://www.skills.google/paths/11/course_templates/49
https://www.skills.google/paths/11/course_templates/178
https://www.skills.google/paths/11/course_templates/2
https://www.skills.google/paths/11/course_templates/99
https://www.skills.google/paths/11/course_templates/864
https://www.skills.google/paths/11/course_templates/443
https://www.skills.google/paths/11/course_templates/648
https://www.skills.google/paths/11/course_templates/625
https://www.skills.google/paths/11/course_templates/636
```
5. Cliquer sur **Insert**.

### 5. Ajouter des sources par recherche web
Gemini Notebook peut chercher des pages publiques sur un sujet et les proposer comme sources.
1. Dans le panneau **Sources**, régler les options de recherche sur **Web** et **Fast Research**.
2. Remplacer *Search the web for new sources* par le sujet voulu, par exemple :
```text
site:cloud.google.com Google Cloud Billing budgets and alerts
```
   `site:cloud.google.com` favorise ce site, mais d'autres peuvent apparaître.
3. Lancer la recherche avec la flèche **→**.
4. Cocher les sources à garder dans la liste proposée.
5. Cliquer sur **Import**.

### 6. Gérer les sources
Chaque source peut être activée ou désactivée, renommée ou supprimée :
- **Choisir les sources d'une question** : cocher ou décocher la source dans le panneau. Une source décochée n'est pas utilisée, sauf si toutes sont décochées.
- **Renommer** : survoler la source, menu **⋮** → **Rename source**, saisir par exemple `Exam guide`, puis **Save**.
- **Supprimer** : survoler la source, menu **⋮** → **Remove source**.
- **Regrouper** : au-delà de cinq sources, le bouton **Label Sources** les range automatiquement par thèmes.

### 7. Prendre des notes
1. Dans le panneau **Studio**, cliquer sur **Add note** pour ouvrir l'éditeur.
2. Écrire sa note ou y copier une réponse du chat.
3. Cliquer sur **Convert to source** : la note rejoint les sources et sert aux réponses suivantes.

### 8. Générer un glossaire
But : un document de référence qui définit tous les services Google Cloud et sigles cités dans les supports.
1. Dans le panneau **Studio**, cliquer sur **Reports** pour ouvrir *Create report*.
2. Choisir **Create Your Own**.
3. Dans *Describe the report you want to create*, saisir :
```text
En te basant uniquement sur les sources fournies, génère un glossaire complet.
Il doit définir tous les termes, services et sigles Google Cloud liés aux objectifs
de l'examen Associate Cloud Engineer.
```
4. Cliquer sur **Generate now**.

## Vérifier
- Le panneau **Sources** liste le guide d'examen, les pages du parcours et les sources importées par la recherche.
- Une question dans le chat (par exemple « Quels sont les domaines de l'examen et leur poids ? ») renvoie une réponse avec des citations vers les sources.
- Le glossaire apparaît dans le panneau **Studio**.

## En cas de problème
- **Limite de sources atteinte** : l'offre standard est limitée à 50 sources par carnet ; supprimer les sources les moins utiles ou passer à une offre supérieure.
- **Page web refusée** : la page est payante, demande une connexion ou bloque l'accès ; télécharger le contenu et l'ajouter comme fichier, ou coller le texte.
- **Libellés différents** : l'interface peut être traduite en français ; les boutons gardent la même place.

## Liens
- [[GCP Gemini Notebook]]
- [[Google Cloud Platform]]
- Cours source : https://www.skills.google/paths/11/course_templates/77/html_bundles/642126
