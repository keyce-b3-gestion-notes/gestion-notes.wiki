cat << 'EOF' > Conventions-de-l-equipe.md
# Conventions de l'équipe

## Organisation des branches (GitFlow)

* `main` : version publiée, protégée (aucun push direct, mise à jour via PR et tags `v*`).
* `develop` : branche d'intégration, protégée (aucun push direct, mise à jour via PR).
* `feature/<numéro>-<sujet>` : créée depuis `develop` pour chaque issue.
* `release/<version>` : préparation d'une version (`pyproject.toml` et `gestion_notes/__init__.py`).
* `hotfix/<version>` : correction d'un incident de production à partir de `main`, puis report dans `develop`.

## Commits, revues et règles

* Format **Conventional Commits** obligatoire (ex. `feat(cli): ajouter le tri`, `docs: documenter installation et usage`).
* Commits atomiques et nettoyage de la branche avec `git rebase -i develop` avant le premier push.
* Interdiction de pousser des secrets (`.env`, clés, mots de passe, tokens) ou des fichiers > 5 Mo, et interdiction du `git push --force` sur une branche partagée.
* Déclarer l'utilisation d'outils d'IA dans la description de la Pull Request.
* Revue réelle par un autre membre avant fusion (`Harold -> Antagana -> Darryl -> Njeunoun -> Mekoulou -> Harold`).
EOF