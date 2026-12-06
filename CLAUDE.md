# Dépôt perso : dotfiles

Ce dépôt n'est pas un projet de code : il sert à retrouver mon environnement (zsh, p10k, git, Claude) sur une nouvelle machine.
Dépôt perso : le mode dépôt perso du CLAUDE.md global s'applique.

## Règles propres
- Ne touche jamais aux secrets (tokens, clés SSH, `.env`) et ne les ajoute jamais au dépôt.

## Structure
- `install.sh` : crée les liens symboliques de ce dépôt vers `$HOME`.
- `claude/CLAUDE.md` : mon CLAUDE.md global (lié vers `~/.claude/CLAUDE.md`). Ne pas le confondre avec ce fichier.
- `claude/settings.json` : mes réglages Claude, sans les hooks d'Orca. Ne pas le lier : Orca réécrit `~/.claude/settings.json` à son démarrage. `install.sh` fusionne ce fichier dedans avec `claude/merge-settings.py`, qui additionne les listes : retirer une permission demande de la retirer aussi de `~/.claude/settings.json`.
- `claude/skills/` : mes skills perso, liés un par un vers `~/.claude/skills/`.
- `git/.gitconfig` et `git/ignore` : config git et gitignore global (lié vers `~/.config/git/ignore`).
- `docs/superpowers/specs/` : les specs. Les plans ne sont jamais commités (`git/ignore`).
