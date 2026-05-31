---
description: Conventions de migrations de base de données, chargées uniquement quand on touche aux migrations.
globs: db/migrations/**, migrations/**, **/*.sql
---

# Règles migrations

> Filtrées par chemin. Adaptez les globs à votre arborescence.

- `<Outil de migration : ex. golang-migrate, alembic, prisma migrate>`
- Toujours fournir un down/rollback réversible.
- Une migration = un changement logique. Pas de mélange schéma + données massives.
- `<Convention de nommage des fichiers : timestamp_description>`
- Ne jamais éditer une migration déjà mergée/appliquée — en créer une nouvelle.
- `<Index : créer en CONCURRENTLY si la base le supporte, hors transaction>`
- Vérifier l'impact sur les données existantes (NOT NULL, defaults, contraintes).
