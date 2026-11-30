# Installation et utilisation

## Prérequis
- Python 3.10 ou supérieur
- Git et GitHub CLI (`gh`)

## Installation en local (Windows, macOS, Linux)
1. Cloner le dépôt `Groupe-1-Git/gestion-notes` via `git clone`.
2. Activer les hooks partagés : `git config core.hooksPath .githooks`
3. Installer les dépendances : `python -m pip install -e ".[dev]"`

## Exécution et tests
- Lancer l'outil : `python -m gestion_notes donnees/exemple.csv`
- Lancer les tests : `python -m pytest`
