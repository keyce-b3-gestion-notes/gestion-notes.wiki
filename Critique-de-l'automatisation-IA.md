# Critique de l'automatisation IA

## 1. Dispositif mis en place
Nous avons intégré une **pré-revue automatique des Pull Requests** via GitHub Actions (`.github/workflows/ia-pr-review.yml`) en utilisant **GitHub Models** (`openai/gpt-4o-mini`) avec l'authentification native `GITHUB_TOKEN` (`models: read`). À chaque ouverture ou mise à jour d'une PR, le workflow extrait le diff Git et publie un commentaire synthétique signalant les cas limites potentiels, les tests manquants et les points de style.

## 2. Apports constatés
- **Détection rapide d'oublis simples** : oubli de tests sur un cas limite (ex. note égale au seuil `10.0`), fichier non formaté ou variable inutilisée avant même la relecture humaine.
- **Gain de temps pour le relecteur** : le binôme relecteur dispose d'une première grille de lecture structurée sur le diff.
- **Zéro secret externe** : l'usage de `GITHUB_TOKEN` avec `models: read` évite d'exposer une clé API tierce dans le dépôt.

## 3. Limites et risques identifiés
- **Faux positifs et hallucinations** : le modèle ne dispose que d'un extrait du diff (`head -c 12000`) et ignore le reste du dépôt ; il peut réclamer une fonction ou un test qui existe déjà dans un autre module.
- **Absence d'exécution réelle** : contrairement à `pytest` et `ruff`, le LLM ne compile ni n'exécute le code ; une réponse plausible en apparence peut masquer un bug réel.
- **Quotas et disponibilité** : les appels à GitHub Models sont soumis à des limites de débit (*rate limits*) et à une taille maximale de contexte ; un diff volumineux est tronqué.
- **Confidentialité du code** : envoyer du code source vers un service d'inférence externe impose de vérifier la politique de confidentialité du fournisseur sur un projet réel.

## 4. Règle d'usage retenue dans l'équipe
La pré-revue IA reste strictement **consultative** : elle publie un simple commentaire (`pull-requests: write`) mais ne peut **ni approuver ni fusionner** une Pull Request. La validation finale reste obligatoirement assurée par un membre humain de l'équipe et par la CI déterministe (`pytest` + `ruff`).