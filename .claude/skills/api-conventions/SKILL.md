---
name: api-conventions
description: Génère ou revoit un endpoint/handler d'API en suivant les conventions d'équipe pour le routing, la validation, la gestion d'erreurs, la journalisation et les tests. À utiliser pour tout nouvel endpoint.
---

# Conventions API

> Remplacez les `<...>` par les choix réels de votre stack, puis supprimez ce bloc.

## Stack
- Framework / router : `<ex: chi, express, fastapi>`
- Accès DB : `<ex: sqlc, prisma, sqlalchemy>` — jamais de SQL brut dans les handlers
- Journalisation : `<ex: zap, pino, structlog>` — jamais de print/console.log
- Tests : `<ex: testify, vitest, pytest>` — tests en table préférés

## Structure d'un handler
1. Parser/valider l'entrée (rejeter tôt avec une erreur claire)
2. Récupérer l'utilisateur depuis le contexte d'auth (`<clé/middleware>`)
3. Appeler la couche métier/DB, pas de logique inline
4. Mapper les erreurs vers le bon code HTTP
5. Journaliser les erreurs avant de retourner

## Pièges
- `<param de route manquant retourne "" et non une erreur — toujours vérifier>`
- `<le wrapper d'erreur ne logue pas — loguer séparément avant de retourner>`
- `<type nullable de la couche DB : vérifier .Valid/.exists avant lecture>`
- `<les tests doivent utiliser le client de test in-memory, pas un vrai serveur>`

## Sortie attendue
Handler + test couvrant cas nominal, validation invalide, et échec d'auth.
