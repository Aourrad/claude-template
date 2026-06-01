# Template de démarrage Claude Code

Structure réutilisable pour démarrer chaque nouveau projet avec Claude Code
correctement configuré dès le premier commit. Dérivé du guide
[`template.md`](template.md) (« Au-delà du prompt : Claude Code »).

## Ce qu'il y a dedans

```text
.
├── .claude/
│   ├── settings.json                  # permissions (allowlist), hooks, env — commité
│   ├── settings.local.json.example    # overrides perso → copier en settings.local.json
│   ├── agents/                         # sous-agents (contexte isolé, outils scopés)
│   │   ├── pr-review.md
│   │   ├── test-writer.md
│   │   └── debugger.md
│   ├── skills/                         # prompts réutilisables invoqués avec /nom
│   │   ├── summarize-changes/SKILL.md
│   │   └── api-conventions/SKILL.md
│   ├── commands/
│   │   └── techdebt.md
│   └── rules/                          # instructions filtrées par chemin (glob)
│       ├── frontend.md
│       └── migrations.md
├── CLAUDE.md                           # garde-fou chargé à chaque session — commité
├── CLAUDE.local.md.example             # notes privées → copier en CLAUDE.local.md
├── .mcp.json                           # serveurs MCP partagés (GitHub, Context7)
├── notes/                              # mémoire projet (logs de session, décisions)
└── .gitignore
```

## Démarrer un nouveau projet

1. **Copier** ce dossier (ou cloner ce repo template) à la racine de votre projet.
2. **Remplir les placeholders** `<...>` dans [CLAUDE.md](CLAUDE.md) :
   commandes build/test/lint, architecture, pièges connus.
3. **Activer vos fichiers locaux** (non commités) :
   ```bash
   cp CLAUDE.local.md.example CLAUDE.local.md
   cp .claude/settings.local.json.example .claude/settings.local.json
   ```
4. **Configurer les hooks** dans [.claude/settings.json](.claude/settings.json) :
   remplacez les commandes `<...>` de lint/test par celles de votre stack.
5. **Activer les MCP** voulus dans [.mcp.json](.mcp.json) et exporter les
   variables d'environnement requises (jamais de secret en clair).
6. **Adapter** agents, skills et rules à votre projet, supprimez ce qui ne sert pas.

## Principes (résumé du guide)

- **CLAUDE.md est une infrastructure qui capitalise.** Chaque erreur de Claude
  est une règle à écrire. Terminez vos prompts par « Mets à jour CLAUDE.md pour
  ne pas répéter ça ».
- **Gardez CLAUDE.md court.** Filtre simple : « supprimer cette ligne
  causerait-elle une erreur ? » Si non, coupez.
- **Skills > commands.** Mettez le nouveau travail réutilisable dans `skills/`.
- **Sous-agents de review en lecture seule.** Un reviewer qui peut éditer
  commence à corriger en silence ce qu'il devrait signaler.
- **Donnez à Claude un moyen de vérifier son travail** (hooks + tests).

## Sécurité

- `CLAUDE.local.md`, `settings.local.json` et `.env` sont gitignorés.
- Ne mettez **jamais** de secret dans un fichier commité (`CLAUDE.md`, `.mcp.json`).
- Les credentials MCP passent par des variables d'environnement.
- Lisez tout `SKILL.md` tiers ligne par ligne : un skill est du code exécutable.

Voir [template.md](template.md) pour le guide complet.
