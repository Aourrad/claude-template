# Au-delà du prompt : Claude Code — Guide complet (traduction FR + mises à jour)

> **Source originale** : [arps18.github.io/posts/claude-code-mastery](https://arps18.github.io/posts/claude-code-mastery)  
> **Publié** : 26 mai 2026  
> **Traduction & vérification** : 29 mai 2026  
>
> ⚠️ **Avertissement de fiabilité** : ce guide décrit un écosystème qui évolue très vite. Les **numéros de version de modèle (Opus 4.7 / 4.8), les benchmarks chiffrés, les commandes slash et les fonctionnalités datées** ci-dessous sont rapportés depuis l'article source et n'ont **pas tous été revérifiés contre la documentation officielle Anthropic**. Traitez-les comme des indications, pas comme des faits garantis, et vérifiez sur [code.claude.com/docs](https://code.claude.com/docs/en/overview) avant de vous appuyer dessus.

---

## ⚠️ Rapport de vérification — Ce qui a changé depuis la publication

| Élément | Dans l'article (26 mai) | État actuel (29 mai) |
|---|---|---|
| **Modèle recommandé** | Claude Opus 4.7 | **Opus 4.8 sorti le 28 mai 2026** — à préférer |
| **Stars mattpocock/skills** | "~100k stars" | **~110k stars** (ordre de grandeur observé fin mai sur GitHub) |
| **Dynamic Workflows** | Non mentionné | **Nouvelle fonctionnalité Claude Code (28 mai)** : orchestration de centaines de sous-agents en parallèle — research preview |
| **Fast mode Opus 4.8** | Non applicable | 2,5× plus rapide, **3× moins cher** que le fast mode précédent |
| **Documentation** | `code.claude.com/docs` | Confirmé ✅ |
| **install mattpocock/skills** | `npx skills@latest add mattpocock/skills` | Confirmé ✅ |
| **/goal, /rewind, /batch, /voice, /focus…** | Listés | Confirmés ✅ dans le cheatsheet officiel |
| **Jeffallan/claude-skills — 66 profils** | Affirmé | Non contredit ✅ |

> 📌 **Correction principale à retenir** : toutes les références à "Opus 4.7" dans l'article désignent maintenant **Opus 4.8** (sorti le 28 mai 2026, même tarif, meilleures perf en coding agentique : 88,6 % sur SWE-bench vs 87,6 %, et 4× moins de bugs non signalés dans son propre code).

---

# Au-delà du prompt : Claude Code

*27 min de lecture*

---

J'ai perdu quarante minutes sur un refactor que `claude` aurait livré en quatre. Le gap n'était pas le modèle. C'était tout ce qui l'entoure. L'utilisateur casual tape des prompts, prend la première suggestion, et traite `claude` comme de l'autocomplétion habillée. Moi, je le fais tourner comme un agent programmable : mémoire persistante, commandes personnalisées, sessions parallèles sur des worktrees, et une structure de projet qui s'affine chaque semaine. Ce guide suppose que vous avez déjà tapé `claude` dans un terminal. On va aller beaucoup plus loin…

Place au concret.

---

## 1. Claude Code au-delà des bases

Arrêtez de traiter Claude Code comme un chatbot prompt-et-attend. Traitez-le comme un agent autonome qui a besoin de garde-fous, et tout votre workflow change. Le principe central de l'équipe Claude Code chez Anthropic est simple : **donnez à Claude un moyen de vérifier son propre travail**. Sans cette boucle, vous êtes le seul signal de feedback. Avec elle, Claude itère jusqu'à ce que le code tourne vraiment. L'équipe estime ce seul changement à un gain de qualité de 2 à 3×.

Quelques patterns qui changent votre quotidien.

**Explorer, planifier, puis coder.** Appuyez deux fois sur `Shift+Tab` pour entrer en mode plan (lecture seule). Laissez Claude lire les fichiers, tracer les flux, cartographier le modèle de données. Récupérez un plan. Puis exécutez. Ignorez le mode plan pour les petits correctifs. Utilisez-le dès qu'une modification touche plus d'un fichier.

**Traitez le mode plan comme un design doc.** Un Claude écrit le plan. Ouvrez un second Claude dans une session fraîche et demandez-lui de le critiquer comme un staff engineer — pas de biais de contexte, il détecte vraiment les lacunes. Si l'implémentation déraille, revenez en mode plan et re-planifiez avec des étapes de vérification intégrées.

**Référencez, ne décrivez pas.** Évitez "regarde le module d'auth" — tapez `@src/auth/login.py`. Évitez de coller une erreur — pipez-la avec `cat error.log | claude`. Le contexte exact bat la description approximative à chaque fois.

**Déléguez, ne faites pas du pair-programming.** Cat Wu (équipe Claude Code) est directe : "Le modèle performe mieux si vous le traitez comme un ingénieur à qui vous déléguez, pas comme un pair-programmeur que vous guidez ligne par ligne." Rédigez un brief clair en amont. Puis laissez tourner.

> 💡 **Tip** : Appuyez sur `Ctrl+G` pour ouvrir le plan de Claude dans votre éditeur et le modifier avant qu'il ne passe à l'implémentation. Le plan n'est que du texte — façonnez-le avant qu'il ne devienne du code.

> 💡 **Tip** : Quand Claude fait une erreur, terminez votre prompt par "Mets à jour CLAUDE.md pour ne pas répéter ça." L'équipe Claude Code rapporte que Claude est "étonnamment bon pour s'écrire ses propres règles" à partir de ses propres échecs. Cette habitude cumule plus d'effets que n'importe quoi d'autre dans ce guide.

---

## 2. Le répertoire .claude, vraiment compris

La plupart des gens ouvrent `.claude/`, repèrent `CLAUDE.md`, et passent à autre chose. C'est en réalité un système de configuration en couches.

Deux portées. La portée **projet** se trouve dans `.claude/` à la racine du repo, commitée pour que l'équipe la partage. La portée **globale** se trouve dans `~/.claude/` et accompagne chaque projet sur votre machine.

**Modèle mental :** les fichiers projet décrivent le projet, les fichiers globaux vous décrivent, vous.

| Fichier | Portée | Commité | Ce que ça fait |
|---|---|---|---|
| `CLAUDE.md` | Projet + global | Oui | Instructions chargées à chaque session |
| `CLAUDE.local.md` | Projet seulement | Non (gitignore) | Vos notes privées de projet |
| `settings.json` | Projet + global | Oui | Permissions, hooks, env vars, modèle par défaut |
| `settings.local.json` | Projet seulement | Non | Overrides personnels, auto-gitignorés |
| `.mcp.json` | Projet seulement | Oui | Serveurs MCP partagés avec l'équipe |
| `skills/<name>/SKILL.md` | Projet + global | Oui | Prompts réutilisables invoqués avec `/nom` |
| `commands/*.md` | Projet + global | Oui | Slash commands mono-fichier |
| `agents/*.md` | Projet + global | Oui | Définitions de sous-agents |
| `rules/*.md` | Projet + global | Oui | Instructions thématiques, optionnellement filtrées par chemin |

Structure typique :

```text
my-repo/
├── .claude/
│   ├── settings.json
│   ├── agents/
│   │   ├── pr-review.md
│   │   └── test-writer.md
│   ├── skills/
│   │   └── api-conventions/SKILL.md
│   └── rules/
│       ├── frontend.md        # filtré sur src/frontend/
│       └── migrations.md      # filtré sur db/migrations/
├── CLAUDE.md                  # commité, partagé équipe
├── CLAUDE.local.md            # gitignored, personnel
└── .mcp.json                  # serveurs MCP partagés
```

**Quelques erreurs fréquentes.**

`CLAUDE.md` **cascade.** Dans un monorepo, `root/CLAUDE.md` et `root/services/billing/CLAUDE.md` se chargent tous les deux pendant que vous travaillez sur le service billing.

`rules/*.md` **est filtré par chemin.** Les instructions spécifiques aux migrations n'ont pas à alourdir chaque session via `CLAUDE.md` — elles vont dans `.claude/rules/migrations.md` avec un glob.

**Les Skills valent mieux que les commands.** Les deux enregistrent des slash commands, mais les skills supportent les fichiers annexes, `disable-model-invocation`, les outils autorisés et les overrides d'agent. Mettez le nouveau travail dans `skills/`.

> 💡 **Tip** : Exécutez `claude project purge ~/path/to/repo --dry-run` pour voir exactement quel état local Claude détient pour un projet — pratique avant de passer un laptop à quelqu'un.

---

## 3. CLAUDE.md, comme l'équipe Claude Code l'écrit

`CLAUDE.md` se charge au début de chaque session. Mal rédigé, Claude répète les mêmes erreurs. Bien rédigé, le même prompt produit du code que vous shippez vraiment.

L'équipe Claude Code s'intéresse à deux choses, et le reste est du bruit.

**Restez court.** Les fichiers longs enterrent les règles qui comptent. Pour chaque ligne, appliquez ce filtre : "Supprimer cette ligne causerait-elle une erreur de Claude ?" Si non, coupez. Le fichier n'est pas une base de connaissance — c'est un garde-fou.

**Laissez Claude écrire ses propres règles.** Chaque fois que Claude fait une erreur, dites-lui de "mettre à jour CLAUDE.md pour ne pas répéter ça." Au bout de quelques semaines, le fichier devient une liste distillée de tous les pièges de votre projet, rédigée dans la formulation exacte à laquelle le modèle répond.

### 3.1 Le vrai CLAUDE.md de l'équipe Claude Code

Lors d'une conférence, l'équipe Claude Code a montré le `CLAUDE.md` qu'elle commite dans son propre repo. Toute l'équipe y contribue plusieurs fois par semaine.

```markdown
# Workflow de développement

**Toujours utiliser `bun`, pas `npm`.**

# 1. Faire les changements

# 2. Typecheck (rapide)
bun run typecheck

# 3. Lancer les tests
bun run test -- -t "nom du test"    # Suite unique
bun run test:file -- "glob"          # Fichiers spécifiques

# 4. Lint avant de commiter
bun run lint:file -- "file1.ts"
bun run lint

# 5. Avant de créer une PR
bun run lint:claude && bun run test
```

Relisez ça. Commandes de build que Claude ne peut pas deviner, l'ordre exact d'exécution, les invocations de tests unitaires, le rituel pré-PR. Pas de préférences de style, pas de visite guidée, pas de platitudes.

L'équipe utilise aussi `@claude` dans les commentaires de PR :

```text
nit: utilise un littéral de chaîne, pas un enum ts
@claude ajoute dans CLAUDE.md de ne jamais utiliser les enums, préférer les unions littérales
```

Il appelle ça l'"Ingénierie Composée" — chaque review de PR devient une amélioration de `CLAUDE.md`.

Template complet selon la même philosophie :

```markdown
# Style de code
- Utiliser les modules ES (import/export), pas CommonJS (require)

# Workflow
- Toujours utiliser `bun`, pas `npm`
- Lancer `bun run typecheck` avant de déclarer terminé
- Ne jamais pusher sur main directement. Toujours ouvrir une PR.

# Architecture
- Toutes les routes API passent par src/api/middleware/auth.ts
- Les nouvelles requêtes DB vont dans src/db/queries/. Pas de SQL brut inline.

# Pièges
- `User` et `UserRecord` sont des types distincts. UserRecord = ligne DB, User = objet runtime.
- `formatCurrency` suppose USD. Pour l'international, utiliser `formatCurrencyByLocale`.
```

La section "Pièges" est la plus précieuse. Chaque entrée a démarré comme une vraie erreur de Claude sur une vraie PR.

**À éviter dans `CLAUDE.md` :** conventions standard du langage, descriptions fichier par fichier, longs tutoriels, docs API, tout ce qui change souvent.

> 💡 **Tip** : Des mots comme `IMPORTANT` ou `VOUS DEVEZ` améliorent l'adhérence. Utilisez-les avec parcimonie pour qu'ils gardent leur poids.

Importez d'autres fichiers avec la syntaxe `@chemin` :

```markdown
Voir @README.md pour l'overview du projet et @package.json pour les scripts.
@~/.claude/mes-preferences.md
```

### 3.2 Fichiers CLAUDE.md publics qui valent le coup d'être étudiés

- **[mattpocock/skills CLAUDE.md](https://github.com/mattpocock/skills/blob/main/CLAUDE.md)** : conventions pour l'écriture et les tests de skills
- **[anthropics/claude-code-action](https://github.com/anthropics/claude-code-action)** : le repo d'Anthropic, traité comme les outils internes
- **[awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)** : liens vers des dizaines de `CLAUDE.md` publics par écosystème
- **[claudelog.com](https://claudelog.com/)** : exemples communautaires organisés par stack

Lisez-en trois, puis rédigez le vôtre.

---

## 4. CLAUDE.local.md comme outil quotidien

`CLAUDE.local.md` se place à côté de `CLAUDE.md`, se charge de la même façon, et ne quitte jamais votre machine. Il va directement dans `.gitignore`.

Voici comment je l'utilise. Après chaque PR, les reviewers laissent des commentaires. Au lieu d'essayer de les garder en tête, je les colle dans `CLAUDE.local.md` dès que je les lis. Au fil des semaines, ça devient un fichier de règles personnelles calibré sur les feedbacks que je reçois.

```markdown
# Notes de review personnelles (privées)

# Feedback des PRs
- Les nouveaux consumers SQS ont besoin d'une DLQ et d'alertes dans la même PR
- Utiliser `Optional<T>` plutôt que les retours null
- Les tests des nouveaux endpoints doivent inclure le cas d'échec d'auth
- Préférer les named tuples aux dicts simples pour les types de retour à 3+ champs

# Mes propres habitudes à corriger
- Arrêter d'utiliser `console.log` ; utiliser le logger du projet
- Toujours mettre à jour la spec OpenAPI quand on ajoute des endpoints
```

Chargé à chaque session. Claude inclut maintenant le test d'échec d'auth et met à jour la spec OpenAPI sans que je lui demande.

> 💡 **Tip** : Purgez après quelques semaines. Ce qui est devenu automatique peut sortir. Le fichier doit capturer ce qui est encore en flux.

---

## 5. Les Skills, en profondeur

Les Skills transforment Claude Code d'"agent qui peut tout faire" en "agent qui fait les trois choses spécifiques dont votre projet a besoin, de la façon dont votre équipe les fait."

### 5.1 Ce que les Skills sont vraiment

La semaine dernière j'avais besoin que Claude résume mon diff non commité de la même façon à chaque fois — j'ai déposé un dossier dans `~/.claude/skills/` et c'était réglé. Ce dossier, c'est le skill. Dedans se trouve un `SKILL.md` avec frontmatter et instructions, et le nom du dossier devient la slash command que vous tapez au prompt.

Le plus petit exemple qui se rend utile :

```markdown
---
description: Résume les changements non commités et signale les risques. À utiliser quand l'utilisateur demande ce qui a changé, veut un message de commit, ou demande à revoir son diff.
---

## Changements actuels

!`git diff HEAD`

## Instructions

Résume les changements en deux ou trois points, puis liste les risques : gestion d'erreurs manquante, valeurs hardcodées, tests à mettre à jour.
```

Sauvegardez ça dans `~/.claude/skills/summarize-changes/SKILL.md` et `/summarize-changes` apparaît dans chaque session.

**Trois choses qui rendent les Skills puissants :**

- **Disclosure progressive.** Au démarrage de session, Claude ne lit que les descriptions du frontmatter (~100 tokens chacune). Le `SKILL.md` complet et les fichiers annexes ne sont tirés que quand le skill se déclenche.
- **Chaque skill est son propre dossier**, donc vous pouvez y mettre un répertoire `templates/`, des docs de référence, des scripts.
- **Shell inline.** Toute ligne commençant par `!` exécute la commande à l'invocation et injecte la sortie directement dans le prompt.

Le frontmatter offre des options :

```yaml
---
name: mon-skill
description: Quand utiliser ce skill
disable-model-invocation: true  # ne se déclenche que sur /mon-skill explicite
allowed-tools: Read, Grep, Bash
agent: read-only
---
```

> 💡 **Tip** : Utilisez `disable-model-invocation: true` pour les skills à effets de bord. Vous voulez que `/ship` déploie seulement quand vous le tapez explicitement, pas quand Claude décide que c'est pertinent.

### 5.2 Écrire un vrai Skill : conventions API Go

```text
.claude/skills/go-handler/
├── SKILL.md
├── templates/
│   └── handler.go.tmpl
└── examples/
    └── healthz.go
```

```markdown
---
description: Génère un nouveau handler HTTP dans notre service Go en suivant les conventions d'équipe pour le routing, la validation, la gestion d'erreurs, et les tests.
---

# Skill Handler HTTP Go

## Stack
- Go 1.22 avec le router chi
- sqlc pour les requêtes typées, jamais de SQL brut dans les handlers
- zap pour la journalisation structurée, jamais fmt.Println
- testify pour les assertions, tests en table préférés

## Pièges
- `chi.URLParam` retourne `""` pour les params manquants, pas d'erreur. Toujours vérifier.
- Notre `httperr.Wrap` ne logue pas. Loguer séparément avec `h.log.Error` avant de retourner.
- Le middleware d'auth injecte via `context.Value(authkey.User)`. Type-assert vers `*models.User`.
- Les strings nullable sqlc utilisent `pgtype.Text`. Vérifier `.Valid` avant `.String`.
- Les tests doivent utiliser `httptest.NewRecorder` et `httptest.NewRequest`. Pas de vrai serveur.
```

Un nouveau développeur peut shipper un endpoint totalement conforme aux conventions dès le premier jour.

### 5.3 Skills populaires à installer

**[mattpocock/skills](https://github.com/mattpocock/skills)** — le repo de skills le plus populaire, avec **~110k stars** (était à ~100k à la parution de l'article, maintenant à ~110k). Quelques incontournables :

- `/grill-me` : vous interroge sur un plan avant d'écrire du code
- `/tdd` : enforce red-green-refactor strictement
- `/diagnose` : debugging discipliné — reproduire, minimiser, hypothèse, corriger, test de régression

Installation : `npx skills@latest add mattpocock/skills`

**[Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills)** — 66 profils spécifiques par langage : `go-pro`, `python-pro`, `java-architect`, `typescript-pro`, `rust-engineer`, `sql-pro`, etc. Vous les composez. Une tâche Next.js charge `nextjs-developer` + `typescript-pro`.

**Skills officiels Anthropic :**
- `/code-review` : quatre agents en parallèle auditent le diff, résultats scorés par confiance
- `/simplify` : revoit le code récent pour identifier les réutilisations possibles
- `/batch` : distribue une migration sur des dizaines d'agents parallèles dans des worktrees séparés
- `/webapp-testing` : donne à Claude le contrôle Playwright pour tester votre app locale

> 💡 **Tip** : Si vous faites quelque chose plus d'une fois par jour, transformez-le en skill. Tout ce que vous répétez est un skill en attente d'être écrit.

> 💡 **Tip** : Commitez les skills. Ils deviennent du savoir institutionnel — les nouveaux ingénieurs clonent le repo et héritent des pratiques accumulées.

---

## 6. Construire des sous-agents personnalisés

Lancez-en un et il parcourra cinquante fichiers sans gonfler votre session principale, puis vous rend un résumé propre. Contexte isolé. Permissions d'outils scopées. Rayon d'explosion séparé.

Déposez un fichier markdown dans `.claude/agents/` (portée projet) ou `~/.claude/agents/` (portée globale). Le frontmatter déclare nom, description, outils et modèle.

### 6.1 Décortiquer un agent /pr-review

```markdown
---
name: pr-review
description: Revoit le diff de la branche courante par rapport à main, cherche bugs, failles de sécurité, cas limites manqués, et violations de conventions. À utiliser proactivement avant d'ouvrir une PR.
tools: Read, Grep, Glob, Bash
model: opus
---

Vous êtes un staff engineer senior en train de revoir une pull request. Rigoureux, direct, objectif : détecter les problèmes avant les reviewers humains.

## Processus
1. Lancer `git diff main...HEAD`
2. Lancer `git log main..HEAD --oneline`
3. Lire les fichiers complets, pas seulement le contexte du diff
4. Croiser avec CLAUDE.md, CLAUDE.local.md et .claude/rules/

## À signaler
- Bugs de correction : off-by-one, gestion du null, chemins d'erreur, race conditions
- Sécurité : risques d'injection, vérifications d'auth manquantes, secrets dans le code
- Tests manquants pour la nouvelle logique
- Requêtes N+1
- Violations de conventions issues de CLAUDE.md ou rules/

## À NE PAS signaler
- Préférences de style non dans les règles du projet
- Suggestions de refactoring pour du code qui marche
- Tout ce qui est hors de ce diff

## Sortie
Grouper par sévérité (Critique / Haut / Moyen / Bas). Fichier + ligne + problème + correction suggérée. Conclure par un verdict : **SHIPPER**, **CORRIGER D'ABORD**, ou **RETRAVAILLER**.
```

Je le déclenche en tapant `Fais faire une review de ma branche courante par l'agent pr-review.` Le sous-agent travaille dans un contexte isolé, ma session principale reste propre.

Quelques choix notables : la liste `tools` est délibérément en lecture seule — un reviewer qui peut patcher le code commence à rationaliser ses propres corrections. J'ai choisi `model: opus` parce qu'attraper un bug de sécurité avant un reviewer humain vaut le coût. La section "À NE PAS signaler" est ce qui rend la sortie exploitable.

### 6.2 Sous-agents populaires à s'approprier

De l'équipe Claude Code elle-même : `build-validator`, `code-architect`, `code-simplifier`, `oncall-guide`, `verify-app` tournent quotidiennement.

| Agent | Ce qu'il fait |
|---|---|
| `security-reviewer` | injection, auth, secrets, désérialisation non sécurisée |
| `test-writer` | génère des tests, s'associe à code-reviewer en boucle |
| `debugger` | trace les tests en échec jusqu'aux causes racines |
| `performance-auditor` | profile les flux et les requêtes |
| `migration-writer` | génère des migrations DB selon les conventions projet |
| `release-notes-writer` | changelogs à partir de l'historique de commits |

Collections recommandées :
- [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) : 100+ agents
- [hesreallyhim/a-list-of-claude-code-agents](https://github.com/hesreallyhim/a-list-of-claude-code-agents)

> 💡 **Tip** : Chaînez les agents. Session A implémente, puis `Fais vérifier le travail par le sous-agent code-reviewer.` Le reviewer évalue dans un contexte totalement frais, sans biais d'implémentation.

> 💡 **Tip** : Ajoutez `isolation: worktree` au frontmatter pour faire tourner le sous-agent dans son propre worktree git — particulièrement puissant pour distribuer une migration sur des dizaines d'agents parallèles.

---

## 7. Plugins et la Marketplace

Les plugins regroupent skills, hooks, sous-agents et serveurs MCP en une unité installable. Lancez `/plugin` pour ouvrir le navigateur marketplace. Ajoutez des marketplaces communautaires avec `/plugin marketplace add owner/repo`.

**Installations jour-un :**

**`/code-review`** lance quatre agents en parallèle. Deux vérifient la conformité `CLAUDE.md`. Un chasse les bugs. Un lit le git blame pour contexte. Sortie scorée par confiance.

**`/feature-dev`** — le skill le plus installé de la marketplace officielle. Donnez-lui un brief de feature, obtenez du code fonctionnel. Sept phases : exigences, exploration, architecture, implémentation, tests, review, docs.

**Le plugin language server** câble la navigation au niveau symbole et les diagnostics à l'édition directement dans votre session.

**`/security-guidance`** — le skill de sécurité officiel Anthropic.

Catégories de plugins (1 000+ plugins sur 75+ marketplaces en 2026) : git workflow, intelligence de code (LSP), générateurs de doc, tests, automatisation navigateur (Playwright), système de design (Figma), observabilité (Sentry, Datadog).

> 💡 **Tip** : Un `.mcp.json` partagé avec quelques plugins bien choisis permet à un nouvel ingénieur d'être productif en quelques minutes après le clone. Traitez les choix de plugins comme une part de votre processus d'onboarding.

---

## 8. Commandes Claude Code sous-utilisées

La plupart des gens apprennent `/clear`, `/compact` et `/init`, puis arrêtent d'explorer. Le reste de la surface de commandes est là où se cache la vraie productivité.

| Commande | Ce qu'elle fait |
|---|---|
| `/insights` | Analyse vos patterns d'usage ; à lancer une fois par mois |
| `/compact <hint>` | Compresse la session ; le hint contrôle ce qui survit |
| `/copy` | Copie la dernière réponse ; picker interactif pour les blocs de code |
| `/rewind` | Undo pour toute votre session, restaurant code, conversation, ou les deux |
| `/btw` | Question annexe qui n'entre jamais dans l'historique |
| `/context` | Visualise l'usage du contexte |
| `/export <file>` | Exporte la conversation dans un fichier |
| `/branch` | Fork votre session pour essayer quelque chose de risqué |
| `/batch` | Distribue le travail sur des agents parallèles dans des worktrees |
| `/loop <interval>` | Planifie Claude pour tourner en boucle, jusqu'à 3 jours |
| `/schedule` | Version cloud de `/loop`, fonctionne même laptop fermé |
| `/teleport` | Déplace une session entre terminal et web |
| `/focus` | Cache les appels d'outils intermédiaires, ne montre que le résultat final |
| `/voice` | Saisie vocale ; certains de l'équipe codent principalement par la voix |
| `--bare` | Démarrage jusqu'à 10× plus rapide pour l'usage non-interactif `claude -p` |

**`/compact` vs `/clear` :** si vous démarrez une nouvelle tâche vraiment différente, tapez `/clear` et rédigez un brief frais. Si la prochaine tâche s'appuie encore sur ce que vous venez de faire, lancez `/compact` avec un hint sur ce qui doit survivre. `/compact` est un résumé LLM avec perte. `/clear` c'est votre propre brief, rédigé délibérément.

**`/rewind`** dépose un checkpoint à chaque prompt, et ces checkpoints persistent entre sessions. Quand Claude s'engage sur une mauvaise piste, résistez à l'envie de taper "ça n'a pas marché, essaie X." Revenez en arrière avant l'erreur, puis re-promptez avec ce que vous avez appris en le regardant échouer.

> 💡 **Tip** : Utilisez `!` comme escape shell. `!git status` ou `!npm test` s'exécutent immédiatement avec la sortie dans le contexte.

> 💡 **Tip** : Définissez `CLAUDE_CODE_AUTO_COMPACT_WINDOW=400000`. La dégradation du contexte démarre vers 300-400k tokens sur le modèle à 1M, forcez une compaction plus tôt pour rester net.

**Pattern fan-out :** rédigez la liste des tâches d'abord, puis itérez dessus. Migration sur des milliers de fichiers : générez la liste, vérifiez-en trois manuellement, affinez le prompt jusqu'à ce que ces trois reviennent propres, puis lâchez le reste pendant que vous allez chercher un café.

```bash
for file in $(cat files.txt); do
  claude -p "Migre $file de React vers Vue. Retourner OK ou FAIL." \
    --allowedTools "Edit,Bash(git commit *)" \
    --bare
done
```

### 8.1 /goal, la boucle Ralph intégrée

`/goal` fixe une condition d'achèvement, et Claude continue jusqu'à ce que cette condition soit vraie. Chaque tentative d'arrêt déclenche une vérification contre la transcript.

```bash
/goal tous les tests dans test/auth passent et l'étape de lint est propre
```

Exemples réels :

```bash
/goal tous les tests d'intégration dans tests/api passent sans flaquer 3 fois d'affilée
/goal la spec OpenAPI valide et correspond aux formes de réponse réelles
/goal docker compose up tourne proprement et l'endpoint healthcheck retourne 200
/goal la couverture sur src/billing/ dépasse 80% et tous les nouveaux tests ne sont pas des placeholders
```

Choisissez quelque chose de vérifiable et déterministe. Attachez-le à une commande de test, un code de sortie CLI, ou un état de fichier que vous pouvez grepper. "Le code est bien" — c'est déjà perdu.

Compagnons qui s'associent bien :
- `/loop` : répétition à intervalle pour vider un backlog
- `/schedule` : cadence dans le cloud
- Un hook `Stop` : conditionné à votre propre suite de tests ou endpoint CI
- **Mode auto** : supprime les prompts de permission pour que les objectifs longs ne calent pas

> 💡 **Tip** : Combinez `/goal` + mode auto + `/focus`. Rédigez un brief précis, fixez l'objectif, partez. Revenez devant une PR terminée. C'est le workflow que Cat Wu et l'équipe poussent pour **Opus 4.8**.  
> *(Correction : l'article disait Opus 4.7, remplacé par Opus 4.8, sorti le 28 mai 2026)*

---

## 9. Les MCP comme outils de puissance

MCP (Model Context Protocol) est le fil qui transforme Claude Code d'un agent de code en agent conscient du système. Un serveur MCP expose des outils externes à Claude à travers un contrat standard — base de données, canvas de design, tracker d'erreurs, notes — que l'agent peut appeler comme n'importe quel autre outil.

Sans MCP, Claude lit des fichiers et exécute des commandes. Avec MCP, il lit vos tickets Linear, interroge votre Postgres, affiche un composant Figma, récupère des stack traces Sentry en direct, ou lit votre vault Obsidian — sans quitter le terminal.

**Les MCP incontournables en ingénierie :**

| MCP | Ce qu'il débloque |
|---|---|
| GitHub | Gestion du repo, PRs, issues, recherche de code |
| Context7 | Docs de bibliothèques à jour en temps réel ; ajoutez `use context7` à n'importe quel prompt |
| Sentry | Contexte d'erreur réel, stack traces, breadcrumbs |
| Linear | Lire/créer des tickets, mettre à jour le statut |
| Playwright | Automatisation navigateur via snapshots d'accessibilité |
| Figma | Arbre de design live : auto-layout, tokens d'espacement, refs de composants |
| Postgres / Supabase | Requêtes directes sur votre DB de dev |
| Slack | Lire des threads, résumer des discussions, rédiger des réponses |

Les serveurs locaux parlent en stdio, les hébergés chez le vendeur en HTTP avec OAuth :

```bash
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
```

Les MCP partagés par l'équipe vont dans `.mcp.json` à la racine du projet. Les personnels dans `~/.claude.json`.

### 9.1 Un workflow Obsidian réel

Obsidian et Claude Code s'articulent quand vous traitez le vault comme trois niveaux de mémoire.

**Setup :** Installez `obsidian-claude-code-mcp` dans Obsidian. Il expose le vault via WebSocket local sur le port 22360. Déposez un `CLAUDE.md` à la racine du vault.

**Structure de dossiers :**

```text
vault/
├── 00-Inbox/         # capture brute
├── 10-Daily/         # une note par jour
├── 20-Projects/      # notes de projets actifs
│   └── billing-v2/
│       ├── README.md      # objectif, statut, questions ouvertes
│       ├── decisions/     # ADRs
│       └── sessions/      # un log par session Claude
├── 30-Decisions/     # ADRs cross-projet
├── 40-Atoms/         # savoir réutilisable, avec wikilinks
└── 90-Archive/
```

**Les trois niveaux :**

**Stockage chaud : log de session quotidien.** Chaque session écrit une entrée horodatée dans `10-Daily/<aujourd'hui>.md`. Un hook `Stop` automatise l'ajout en fin de session.

**Stockage tiède : notes de projet.** Chaque projet vit dans `20-Projects/`. En démarrage de session, Claude lit le README du projet et les deux ou trois derniers logs de session. Deux semaines de contexte réhydraté en 30 secondes.

**Stockage froid : décisions et atomes.** Les décisions architecturales sont promues dans `30-Decisions/` comme ADRs. Le savoir réutilisable est distillé dans `40-Atoms/` avec des wikilinks.

**Workflows quotidiens :**
- `Qu'y a-t-il dans mon inbox ? Résume et suggère où chaque élément appartient.`
- `Cherche dans 30-Decisions/ tout ce qui concerne les politiques de retry.`
- `Lis les 3 derniers logs de session pour billing-v2. Dis-moi où j'en étais.`

> 💡 **Tip** : Résistez à l'envie d'installer tous les MCP. Chaque serveur étend la liste d'outils que Claude raisonne, et les listes d'outils trop longues dégradent la qualité de décision. Starter set : GitHub, Context7, et un ou deux spécifiques à votre domaine.

---

## 10. Optimiser votre workflow quotidien

**Matin.** Ouvrez Claude Code dans le projet. Parcourez ce que les sous-agents et les jobs planifiés ont produit pendant la nuit. Une fois par semaine, lancez `/insights` et lisez-le vraiment.

**Nouvelle feature.** Démarrez en mode plan, puis éditez le plan avec `Ctrl+G` jusqu'à ce qu'il corresponde à votre vision. Implémentez. Invoquez l'agent `/pr-review` ou ouvrez une session Claude fraîche pour démonter le résultat.

**Bug.** Reproduisez avant de toucher quoi que ce soit. Pipez l'erreur avec `cat error.log | claude` et demandez à Claude d'écrire un test en échec qui reproduit le bug. Seulement après que ce test soit rouge, demandez un correctif. Sauter cette étape, c'est juste une supposition en costume.

**Migrations ou changements en masse.** Utilisez `/batch`. Il vous interroge sur ce que vous voulez vraiment, puis distribue sur des agents parallèles, chacun dans son propre worktree, chacun lançant les tests et ouvrant sa propre PR. Vous devenez revieweur plutôt que typographe.

**Code inconnu.** Confiez-le à un sous-agent : "Utilise un sous-agent pour investiguer comment notre auth gère le refresh de token." Il parcourt des dizaines de fichiers dans sa propre fenêtre de contexte et vous rend un résumé propre. Votre session principale reste non polluée.

**Sessions parallèles.** L'équipe Claude Code appelle ça le plus grand déblocage de productivité. Trois à cinq worktrees git, chacun avec sa session Claude. Utilisez la vue agents (`claude agents`) comme plan de contrôle.

**Pattern Writer/Reviewer.** Session A implémente. Session B review dans un contexte totalement frais. Copiez la review dans Session A, corrigez, répétez jusqu'à ce que Session B cesse de se plaindre.

**Compactez aux jalons.** Après avoir terminé un morceau logique, lancez `/compact Préserver les décisions prises, les fichiers modifiés, et les commandes de test.`

> 💡 **Tip** : Ne laissez jamais Claude déclarer le succès sans preuve — tests, captures d'écran, ou sortie de commande réelle. L'écart confiance-vérification est la principale source de mauvaise sortie.

---

## 11. Conseils de l'équipe Anthropic

L'équipe Claude Code explique que la différence entre les gens qui "captent" Claude et ceux qui le combattent tient à une douzaine d'habitudes. Voici ce que Cat Wu, Thariq et le reste de l'équipe font vraiment au quotidien :

 **"Donnez à Claude un moyen de vérifier son output. Une fois que vous faites ça, Claude itérera jusqu'à ce que le résultat soit excellent."** Le point le plus répété de l'équipe.

 **Utilisez Opus avec effort `high` ou `xhigh` pour presque tout.** Un modèle plus petit qui nécessite plus de corrections finit par être plus lent au total. C'est pourquoi l'équipe choisit Opus par défaut.  
*(Mise à jour : **Opus 4.8** est désormais le dernier modèle — sorti le 28 mai 2026, mêmes tarifs qu'Opus 4.7, meilleures perf en coding agentique)*

 **Tournez 3 à 5 sessions en parallèle.** Les worktrees l'emportent sur les checkouts. Utilisez `claude --worktree` ou l'app Desktop. La vue agents les relie.

 **Maintenez un répertoire de notes par projet, mis à jour après chaque PR.** Dites à Claude d'écrire des notes dans un répertoire et pointez `CLAUDE.md` vers lui. Votre codebase accumule de la connaissance sur elle-même.

 **Construisez une commande `/techdebt`.** Lancez-la en fin de session pour trouver et éliminer le code dupliqué.

 **Le `CLAUDE.md` de l'équipe est partagé et édité plusieurs fois par semaine.** Chaque fois que quelqu'un voit Claude faire une erreur, il ajoute une règle. Traitez-le comme un document vivant.

 **`Esc` deux fois ouvre rewind.** Associez-le aux checkpoints, essayez quelque chose de risqué, constatez l'échec, revenez proprement.

 **Pour les changements UI, configurez Playwright MCP.** L'équipe atteint l'extension Chrome chaque fois qu'elle touche du code web. Claude ouvre un navigateur, clique, et vérifie le résultat.

 **Installez le plugin language server.** Vous attraperez les erreurs de type et les imports inutilisés après chaque édition. Plugin au plus fort impact.

 **Utilisez `/voice` pour prompter.** Vous parlez 3× plus vite que vous tapez, et vos prompts deviennent bien plus détaillés.

 **Mode auto + `/focus` + `/goal`.** Brief précis, objectif fixé, vous partez. Vous revenez devant une PR terminée.

 **Utilisez `Ctrl+G` pour éditer le plan de Claude dans votre éditeur avant l'implémentation.**

 **Demandez à Claude de dessiner des diagrammes ASCII de nouveaux protocoles et codebases.** L'astuce de l'équipe pour comprendre rapidement un code inconnu.

---

## 11 bis. Garde-fous, sécurité et permissions

Tout ce qui précède augmente l'autonomie de Claude. Cette section est le contrepoids : plus l'agent agit seul, plus les garde-fous comptent. Ne sautez pas cette partie sous prétexte que « ça marche ».

**Le mode auto supprime les confirmations — comprenez ce que ça implique.** Quand vous combinez `/goal`, le mode auto et `/loop`, Claude exécute des commandes sans vous demander. C'est puissant pour un backlog de tests, dangereux pour tout ce qui touche au réseau, aux secrets, ou au système de fichiers hors du repo. Réservez le mode auto aux objectifs **vérifiables et réversibles** (tests, lint, édition de fichiers versionnés). Ne l'activez jamais sur une tâche qui peut `push`, supprimer, déployer, ou appeler une API de production.

**Le shell inline (`!`) exécute réellement.** Une ligne `!`commande`` dans un `SKILL.md` ou un prompt s'exécute à l'invocation avec vos droits. N'installez pas de skills tiers sans lire leur `SKILL.md` ligne par ligne — un skill est du code exécutable déguisé en markdown.

**Scopez les outils, surtout pour les agents de review.** Un sous-agent de review doit être en lecture seule (`tools: Read, Grep, Glob`). Un reviewer qui peut éditer commence à corriger en silence ce qu'il devrait signaler. Donnez le minimum d'outils nécessaire à chaque agent.

**Les MCP tiers ont accès à vos données.** Un serveur MCP Postgres requête votre base ; un MCP Slack lit vos threads ; un MCP fichier lit votre disque. Chaque serveur que vous ajoutez est une surface de confiance. N'installez que des serveurs dont vous connaissez l'éditeur, et préférez des credentials de **dev/lecture seule** plutôt que des accès production.

**Secrets et `.gitignore`.** Vérifiez que `CLAUDE.local.md`, `settings.local.json` et tout fichier `.env` sont bien gitignorés. Ne collez jamais de secret dans `CLAUDE.md` (commité et partagé). Pour les credentials MCP, utilisez des variables d'environnement, pas des valeurs en clair dans `.mcp.json`.

**Revue humaine obligatoire.** Aucun des workflows ci-dessus ne remplace une lecture humaine du diff avant merge. `/goal` garantit qu'une condition est vraie, pas que le code est correct ou sûr.

> 💡 **Tip** : Pour un repo d'équipe, commitez un `settings.json` qui définit une **allowlist** d'outils explicite plutôt qu'un blocage permissif. Le défaut sûr est restrictif, élargi au besoin.

---

## 11 ter. Les Hooks : automatiser la boucle de vérification

Les hooks sont la pièce manquante de tout ce guide : ils transforment « vérifier le travail de Claude » d'une habitude manuelle en automatisme. Un hook est une commande shell que Claude Code exécute automatiquement à un moment précis du cycle de vie d'une session.

**Points d'ancrage courants :**

| Hook | Se déclenche | Usage typique |
|---|---|---|
| `PreToolUse` | avant un appel d'outil | bloquer une commande dangereuse, valider une cible |
| `PostToolUse` | après une édition de fichier | lancer `lint`/`typecheck` sur le fichier touché |
| `Stop` | en fin de session/réponse | écrire un log, lancer la suite de tests |
| `UserPromptSubmit` | à chaque prompt envoyé | injecter du contexte, journaliser |

Les hooks se déclarent dans `settings.json` :

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "bun run lint:file -- \"$CLAUDE_FILE\"" }
        ]
      }
    ]
  }
}
```

Ici, chaque fois que Claude édite un fichier, le lint tourne dessus immédiatement — l'erreur revient dans le contexte et Claude la corrige sans que vous interveniez. C'est exactement la « boucle de feedback » que l'équipe décrit, mais rendue automatique.

**Pattern le plus utile : `Stop` + suite de tests.** Conditionnez la fin de session à vos tests. Couplé à `/goal`, Claude ne s'arrête vraiment que lorsque la suite passe.

> 💡 **Tip** : Gardez les hooks **rapides** (typecheck du seul fichier touché, pas du repo entier). Un hook lent à chaque édition rend la session pénible et casse le flow.

> ⚠️ Un hook est du code exécuté automatiquement avec vos droits. Ne copiez pas un `settings.json` de hooks depuis une source non fiable sans le lire.

---

## 11 quater. Dépannage et anti-patterns

Quand ça rate, le problème est presque toujours l'un de ceux-ci.

**Le contexte est saturé / les réponses se dégradent.** Symptôme : Claude oublie des décisions prises plus tôt, se répète, ou ignore `CLAUDE.md`. Cause : la fenêtre de contexte approche de la saturation (la dégradation démarre bien avant la limite). Remède : `/compact` avec un hint, ou `/clear` + brief frais si la tâche a changé. Vérifiez l'occupation avec `/context`.

**Un skill ne se déclenche pas.** Causes fréquentes : le `description` du frontmatter est trop vague (Claude se base dessus pour décider), ou `disable-model-invocation: true` est activé (le skill ne répond alors qu'à l'appel explicite `/nom`). Remède : rendre la `description` explicite sur le *quand utiliser*, ou invoquer la slash command à la main.

**Un MCP ne répond pas.** Vérifiez le transport (stdio local vs HTTP hébergé), l'authentification OAuth expirée, et que le serveur tourne. Trop de serveurs MCP actifs dégradent aussi la qualité de décision : désactivez ceux que vous n'utilisez pas pour la tâche en cours.

**`CLAUDE.md` est ignoré.** Souvent parce qu'il est trop long : les règles importantes sont noyées. Appliquez le filtre (« supprimer cette ligne causerait-elle une erreur ? ») et coupez. Les fichiers de 300+ lignes sont un anti-pattern.

**Claude déclare le succès sans preuve.** L'anti-pattern le plus coûteux. Exigez toujours une sortie de test, une capture, ou un code de retour. Un hook `Stop` conditionné aux tests élimine ce problème à la racine.

**Boucle d'échec (`/goal` qui ne converge pas).** Si l'objectif n'est pas déterministe (« le code est propre »), Claude tourne sans fin. Reformulez en condition vérifiable attachée à une commande ou un code de sortie.

---

## 11 quinquies. Coûts, quotas et multiplateforme

**Le coût est réel.** Pousser « Opus partout en effort `high`/`xhigh` » et « 3 à 5 sessions parallèles » consomme beaucoup de tokens. L'argument (« un modèle plus petit qui demande plus de corrections est plus lent au total ») tient pour du travail complexe, **pas** pour des tâches triviales où un modèle plus léger suffit. Calibrez l'effort à la difficulté réelle de la tâche, et surveillez votre consommation avec `/insights`.

**Sessions parallèles = coût parallèle.** Trois Claude en simultané, c'est trois fois la consommation. Le gain de productivité est réel, mais ce n'est pas gratuit ; gardez-le pour les moments où le parallélisme paie vraiment.

**Multiplateforme.** Les exemples de ce guide supposent macOS/Linux (`bun`, chemins `~/.claude/`, hooks en commandes POSIX). Sous **Windows**, préférez WSL2 pour un comportement cohérent ; les chemins `~/.claude` deviennent `%USERPROFILE%\.claude`, et les commandes de hooks doivent être adaptées (PowerShell ou shell WSL). Vérifiez les séparateurs de chemin et les fins de ligne (CRLF vs LF) dans les fichiers commités.

---

## 12. Ressources

**Documentation officielle**
- [Documentation Claude Code](https://code.claude.com/docs/en/overview)
- [Explorer le répertoire .claude](https://code.claude.com/docs/en/claude-directory)
- [Meilleures pratiques pour Claude Code](https://code.claude.com/docs/en/best-practices)
- [Mémoire (CLAUDE.md, rules, auto memory)](https://code.claude.com/docs/en/memory)
- [Skills](https://code.claude.com/docs/en/skills) · [Subagents](https://code.claude.com/docs/en/sub-agents) · [Plugins](https://code.claude.com/docs/en/plugins) · [MCP](https://code.claude.com/docs/en/mcp) · [Hooks](https://code.claude.com/docs/en/hooks)

**Équipe Claude Code**
- [Blog Anthropic : Meilleures pratiques avec Claude Code](https://claude.com/blog) — chercher l'article « best practices » correspondant à la dernière version d'Opus disponible
- [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

**Skills**
- [mattpocock/skills](https://github.com/mattpocock/skills) : "Skills pour vrais ingénieurs" — ~110k stars
- [Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills) : 66 skills spécifiques par langage
- [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills) : performance et qualité web
- [Anthropic skills cookbook](https://platform.claude.com/cookbook/skills-notebooks-01-skills-introduction)

**Sous-agents**
- [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) : 100+ classés par catégorie
- [hesreallyhim/a-list-of-claude-code-agents](https://github.com/hesreallyhim/a-list-of-claude-code-agents)

**Plugins et marketplaces**
- [Chat2AnyLLM/awesome-claude-plugins](https://github.com/Chat2AnyLLM/awesome-claude-plugins) : 1000+ plugins sur 75+ marketplaces
- [claudemarketplaces.com](https://claudemarketplaces.com/)

**MCPs**
- [Obsidian Claude Code MCP plugin](https://github.com/iansinnott/obsidian-claude-code-mcp)
- [Liste officielle des serveurs MCP](https://github.com/modelcontextprotocol/servers)
- [claude.com/partners/mcp](https://claude.com/partners/mcp)

---

## Notes de clôture

Claude Code a cliqué pour moi quand j'ai arrêté de le traiter comme `ChatGPT` dans un terminal. Le modèle mental a basculé de "je dois écrire ce code" à "je dois configurer Claude pour qu'il écrive ce code bien." La configuration, c'est le travail. L'exécution, c'est la vérification.

**`CLAUDE.md` est une infrastructure qui capitalise.** Chaque erreur de Claude est une règle en attente d'être écrite. Au bout de quelques semaines d'"update CLAUDE.md pour ne pas répéter ça", les mêmes prompts produisent des sorties bien meilleures.

**`CLAUDE.local.md` capture les feedbacks de PR.** Vos reviewers vous donnent des données d'entraînement gratuites. Convertissez les commentaires récurrents en règles.

**Les Skills sont l'unité d'expertise réutilisable.** Si vous avez prompté les mêmes instructions deux fois, vous avez un skill en attente.

**Les sous-agents plutôt que les prompts fourre-tout.** Séparez les préoccupations, gardez chaque contexte propre.

**Les sessions parallèles sont le déblocage que tout le monde sous-estime.** Trois Claude dans trois worktrees, c'est un tout autre ordre de grandeur. Essayez une journée.

La plupart des gens s'arrêtent aux prompts. La vraie valeur est au-delà : structure de répertoires, skills, sous-agents, plugins, MCPs. Vous le configurez, vous l'opérez. La sortie suit la configuration.

---

*Traduction et vérification : 29 mai 2026.*
