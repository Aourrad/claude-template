# CLAUDE.md

> Garde-fou chargé au début de **chaque** session. Gardez-le **court**.
> Filtre de Boris pour chaque ligne : « Supprimer cette ligne causerait-elle une
> erreur de Claude ? » Si non, coupez. Ce n'est pas une base de connaissance,
> c'est un garde-fou.

## Style de code
- Utiliser les modules ES (import/export), pas CommonJS <!-- adapter à votre langage -->
- <Convention de nommage clé du projet>
- <Règle de formatage non triviale que l'outil n'impose pas>

## Workflow
- Toujours utiliser `<gestionnaire de paquets>`, pas `<alternative>`
- Lancer `<commande typecheck>` avant de déclarer terminé
- Lancer `<commande test>` avant d'ouvrir une PR
- Ne jamais pusher sur `main` directement. Toujours ouvrir une PR.

### Commandes (ordre exact que Claude ne peut pas deviner)
```bash
# 1. Faire les changements

# 2. Typecheck (rapide)
<commande typecheck>

# 3. Tests
<commande test pour un seul cas>          # Suite unique
<commande test pour des fichiers précis>  # Fichiers spécifiques

# 4. Lint avant de commiter
<commande lint sur un fichier>
<commande lint global>

# 5. Avant de créer une PR
<commande lint+test combinée>
```

## Architecture
- <Toutes les routes/handlers passent par tel module>
- <Les requêtes DB vont dans tel dossier. Pas de SQL brut inline.>
- <Point d'entrée / frontière système importante>

## Pièges
> Chaque entrée part d'une **vraie** erreur de Claude sur une vraie PR.
> Ajoutez-en en finissant vos prompts par « Mets à jour CLAUDE.md pour ne pas répéter ça. »
- <`TypeA` et `TypeB` sont distincts : l'un = X, l'autre = Y>
- <Telle fonction suppose une valeur par défaut implicite>
- <Tel param manquant retourne "" et non une erreur — toujours vérifier>

## Notes de projet
- Voir @notes/ pour les logs de session et l'état courant du travail.
- Voir @README.md pour l'overview du projet.

<!--
IMPORTANT / VOUS DEVEZ : à utiliser avec parcimonie pour garder leur poids.
Importez d'autres fichiers avec la syntaxe @chemin, ex : @~/.claude/mes-preferences.md
-->
