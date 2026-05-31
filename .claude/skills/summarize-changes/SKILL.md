---
name: summarize-changes
description: Résume les changements non commités et signale les risques. À utiliser quand l'utilisateur demande ce qui a changé, veut un message de commit, ou demande à revoir son diff.
allowed-tools: Read, Grep, Bash
---

## Changements actuels

!`git diff HEAD`

## Instructions

Résume les changements en deux ou trois points, puis liste les risques :
gestion d'erreurs manquante, valeurs hardcodées, tests à mettre à jour,
secrets ou debug oubliés. Termine par une suggestion de message de commit
(format conventionnel : `type(scope): sujet`).
