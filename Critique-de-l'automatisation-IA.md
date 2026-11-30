# Critique de l'automatisation IA

## 1. Cas d'usage mis en place
Nous avons automatisé la **pré-revue des Pull Requests** via GitHub Actions et l'API **GitHub Models** (`openai/gpt-4o-mini`) dans le workflow `.github/workflows/ia-prerevue-pr.yml`. À chaque ouverture ou mise à jour d'une PR vers `develop` ou `main`, le modèle analyse le `git diff` et publie un commentaire synthétique.

## 2. Apports constatés
- **Gain de temps initial :** Détection rapide d'oublis simples (imports inutilisés, absence de gestion d'erreur, oubli de tests) avant même qu'un coéquipier ne relise la PR.
- **Standardisation :** Chaque PR reçoit un premier retour structuré dès sa soumission.

## 3. Limites et risques identifiés
- **Faux positifs et manque de contexte métier :** Le modèle ne voit que les 12 000 premiers caractères du diff et ignore les conventions spécifiques du projet ou l'ensemble de l'architecture.
- **Risque de validation aveugle :** Un relecteur humain pourrait être tenté d'approuver trop vite une PR si le commentaire IA est positif. C'est pourquoi nous avons maintenu l'obligation d'**au moins 1 approbation humaine** dans les Rulesets GitHub.
- **Dépendance réseau et quotas :** En cas d'indisponibilité de l'API GitHub Models ou de dépassement de limite de tokens, le workflow doit échouer gracieusement sans bloquer la fusion.
