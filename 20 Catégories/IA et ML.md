---
type: categorie
aliases: []
---
## En bref
Entraîner, déployer et consommer des modèles : plateformes MLOps, catalogues de modèles d'IA générative accessibles par API et infrastructure GPU.

## Services par besoin
| Besoin | Google Cloud Platform |
|---|---|
| Plateforme ML (entraînement, registre, déploiement) | [[GCP Gemini Enterprise Agent Platform]] |
| Modèles génératifs par API | [[GCP Gemini Enterprise Agent Platform]] |
| Inférence dédiée | Endpoints de GCP Gemini Enterprise Agent Platform |
| Assistant de recherche sur documents | [[GCP Gemini Notebook]] |
| GPU / accélérateurs | GPU et TPU |

Les services en lien ont leur propre note ; les autres sont cités pour situer l'offre.

## Comment choisir
- API serverless pour démarrer vite et payer à l'usage
- Déploiement dédié pour un débit garanti, l'isolation réseau ou un modèle personnalisé
- Vérifier où sont hébergées et traitées les données (enjeu de souveraineté)

## Services de la catégorie
```base
filters:
  and:
    - 'type == "service"'
    - categorie == this
    - not:
        - file.inFolder("90 Templates")
views:
  - type: table
    name: Services
    groupBy:
      property: fournisseur
      direction: ASC
    order:
      - file.name
      - modele
```

## Liens
- [[00 Accueil]]
