# Changelog

Toutes les modifications notables de `inventaire-legacy` pour la livraison de la version `1.0.0`.

## [1.0.0] - 2026-12-18

### Ajouté
- Documentation du dépôt : `README.md`, `CONTRIBUTING.md`, `LICENSE`.
- Suivi de reprise : `AUDIT.md` (audit initial) et `journal.md` (prédiction datée du conflit).
- Modèle `.env.example` sans valeurs sensibles et `.gitignore` adapté au projet Java.

### Corrigé
- Résolution du conflit entre `arrondi` et `nouvelle-tva` (choix retenu : [RÈGLE MÉTIER RETENUE]).

### Sécurité
- Suppression complète de `.env` de tout l'historique Git avant publication.