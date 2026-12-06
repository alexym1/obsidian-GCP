---
type: service
fournisseur: "[[Google Cloud Platform]]"
categorie: "[[IA et ML]]"
modele: SaaS
doc: "https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs"
aliases: ["Gemini Notebook", "Gemini Notebook Enterprise", "NotebookLM", "NotebookLM Enterprise", "Project Tailwind"]
verifie: 2026-11
---
## En bref
Assistant de recherche de Google, nouveau nom de NotebookLM depuis juillet 2026. On y dépose des sources (PDF, documents, pages web, audio…) dans un carnet, puis Gemini répond aux questions en citant ces sources et produit des synthèses, guides et résumés audio ou vidéo. Chaque carnet dispose d'un ordinateur cloud qui écrit et exécute du code pour analyser les données des sources. La version Enterprise, achetée via Google Cloud (seule ou avec Gemini Enterprise), garde les données dans un projet GCP.

## Cas d'usage
- Interroger un corpus de documents (spécifications, contrats, documentation fournisseur) avec des réponses sourcées
- Préparer un guide interne ou une FAQ à partager avec une équipe
- Analyser un fichier de données joint aux sources grâce à l'exécution de code
- Prototyper un usage « RAG » sans développement avant de construire une vraie application

## Exemple
Créer un carnet avec l'API de la version Enterprise (licence et rôle `roles/discoveryengine.notebookLmUser` requis) :
```bash
curl -X POST \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  "https://eu-discoveryengine.googleapis.com/v1alpha/projects/<project_number>/locations/eu/notebooks" \
  -d '{"title": "<titre_du_carnet>"}'
```
La même API sert à lire, partager (`notebooks/<notebook_id>:share`) et supprimer (`notebooks:batchDelete`) les carnets.

## Version grand public ou Enterprise
| Critère | Gemini Notebook | Gemini Notebook Enterprise |
|---|---|---|
| Identité | Compte Google | Cloud Identity ou IdP tiers (Entra ID, Okta, SAML, OIDC) |
| Données | Hébergement non choisi | Projet GCP, multi-région UE ou US, CMEK, VPC Service Controls |
| Partage | Public ou par lien, y compris externe | Limité aux utilisateurs du projet |
| Sources | PDF, Google Docs/Slides, texte, audio, URL… | Les mêmes + DOCX, PPTX, XLSX |
| Historique du chat | Conservé | Propre à la session : enregistrer les réponses en note |

## Points d'attention
- Nom récent : la documentation, les URL et les rôles IAM parlent encore de « NotebookLM »
- Ne pas confondre avec les *Notebooks* de [[GCP Gemini Enterprise Agent Platform]] (Colab Enterprise, Workbench), qui sont des notebooks Jupyter pour le code ML
- Ne pas déposer de documents clients dans la version grand public : utiliser la version Enterprise
- API Enterprise en `v1alpha` : susceptible de changer
- Les carnets sont aussi accessibles dans l'application Gemini, synchronisés avec Gemini Notebook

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
- Catégorie : [[IA et ML]]
- Documentation : https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs
