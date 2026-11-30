# Conventions de l'équipe

## 1. Modèle de branches (GitFlow)
- `main` : code stable prêt pour la livraison (protégée).
- `develop` : branche d'intégration de l'équipe (protégée).
- `feat/<num>-<sujet>`, `fix/<num>-<sujet>`, `docs/<num>-<sujet>`, `chore/<num>-<sujet>` : branches temporaires depuis `develop`.

## 2. Messages de commit (Conventional Commits)
Format obligatoire : `<type>(<portée>): <description>`
Types autorisés : `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `build`, `ci`, `chore`, `revert`.

## 3. Relecture et Pull Requests
- Toute PR cible `develop` et ferme son issue avec `Closes #<num>`.
- Au moins **1 approbation** requise avant fusion.
