---
description: Trouve et propose d'éliminer le code dupliqué ou la dette technique du travail récent. À lancer en fin de session.
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Bash
---

## Changements de la session

!`git diff main...HEAD --stat`

## Instructions

Analyse le code récemment ajouté/modifié et identifie :
- Code dupliqué qui pourrait réutiliser un helper existant
- Abstractions prématurées ou code mort
- TODO/FIXME laissés en place
- Valeurs hardcodées qui devraient être de la config

Pour chaque point : fichier + ligne + proposition concrète.
Classe par impact. Ne propose pas de refactor cosmétique sur du code qui marche.
