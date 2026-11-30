# Journal des incidents

| Date | Incident / Bug | Cause identifiée | Résolution |
| :--- | :--- | :--- | :--- |
| 30/11/2026 | Plantage `ZeroDivisionError` (#1) | `moyenne([])` divisait par `0` | Levée d'une `ValueError` et avertissement CLI |
| 30/11/2026 | Conflit sur `gestion_notes/notes.py` (PR #1) | Branches parallèles sur le même fichier | Réconciliation de la branche et tests mis à jour |
| 30/11/2026 | Conflit prévu sur `__main__.py` (#5 et #6) | Ajout simultané de `--tri` et `Admis`/`Ajourné` | Intégration des deux options dans l'affichage CLI |
