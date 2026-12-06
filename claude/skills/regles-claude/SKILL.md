---
name: regles-claude
description: Use when a rule for Claude should be added, changed or removed (CLAUDE.md, skill, settings, plugin behavior), when Peter says « retiens », « souviens-toi », « à l'avenir », « la prochaine fois » or « note-le », when a session draws a lesson that seems worth keeping, or when Peter asks for an audit of his Claude configuration.
---

# Règles Claude

Chaque règle qui guide Claude a **une seule place**, et **rien ne s'écrit sans l'accord de Peter**. La mémoire automatique est coupée : ce skill la remplace.

## Carte des couches

| Couche | Fichier à modifier | Ce qui y va | Ce qui n'y va pas |
|---|---|---|---|
| Réglages | `~/projects/dotfiles/claude/settings.json`, `<projet>/.claude/settings.json`, `~/projects/dotfiles/git/ignore` | Tout ce qui peut être garanti par l'outil : permissions (`deny`, `ask`), attribution, mémoire coupée, fichiers jamais commités | Une préférence de style ou de façon de travailler |
| Global | `~/projects/dotfiles/claude/CLAUDE.md` | Qui est Peter, comment il travaille dans tous ses projets | Un fait propre à un seul projet |
| Projet | `<projet>/CLAUDE.md` | Les faits du projet et ce qui diffère du global | Une règle déjà dans le global, sauf dans un CLAUDE.md public ou d'équipe (voir plus bas) ; une préférence de Peter dans un CLAUDE.md d'équipe (`teletoutou`) |
| Skills | `<dépôt>/skills/<nom>/SKILL.md` | La procédure d'une tâche qui revient | Une liste de projets dans la description |
| Plugins | aucun : on ne les modifie pas | — | Les écarts à un plugin s'écrivent dans le global |
| Mémoire | aucun : coupée (`autoMemoryEnabled: false`) | Rien | Tout |

Pièges de chemin :
- `~/.claude/CLAUDE.md` est un lien : modifier sa cible dans dotfiles.
- `~/.claude/settings.json` est réécrit par Orca : modifier `dotfiles/claude/settings.json`, puis lancer `~/projects/dotfiles/install.sh`. `merge-settings.py` additionne les listes : pour retirer une permission, la retirer aussi de `~/.claude/settings.json`.

CLAUDE.md public ou d'équipe (`leatherwork-in-traveling-db`, `teletoutou`) : ses lecteurs n'ont pas le global de Peter, il doit se suffire. Y répéter une règle du global est voulu : ce n'est pas un doublon.

Qui l'emporte en cas de conflit : section « Préséance » du global.

## Ajouter, modifier ou retirer une règle

1. **Critère d'entrée.** Une règle se propose quand le problème est déjà revenu, ou quand une seule erreur coûte cher et ne se rattrape pas (publication, suppression, secret). Sinon, ne rien proposer.
2. **Choisir la couche** avec la carte. Si l'outil peut la garantir, c'est un réglage, pas une phrase.
3. **Chercher l'existant**, la règle comme son contraire :
   ```bash
   grep -n -i "<mot-clé>" ~/projects/dotfiles/claude/CLAUDE.md ~/projects/*/CLAUDE.md \
     ~/projects/dotfiles/claude/settings.json ~/projects/*/.claude/settings*.json \
     ~/projects/dotfiles/git/ignore ~/.claude/skills/*/SKILL.md
   ```
   Une règle proche existe : proposer de la modifier, pas d'en ajouter une. Une règle contraire existe : montrer les deux et laisser Peter trancher.
4. **Formuler un principe** : ce qu'il faut faire et pourquoi, en une ou deux lignes. Pas de date, de numéro de PR ni de récit d'incident.
5. **Proposer à Peter** : le fichier, la section, la ligne exacte, et ce qu'elle remplace ou retire. Écrire seulement après son OK, puis proposer le commit selon les règles du dépôt : Peter relit le changement dans le diff.

## Audit

À la demande de Peter, lire toutes les sources :
- `~/projects/dotfiles/claude/CLAUDE.md` et `~/projects/*/CLAUDE.md` (pas `~/projects/references/`) ;
- `~/.claude/settings.json`, `~/projects/dotfiles/claude/settings.json`, `~/projects/*/.claude/settings*.json`, `~/projects/dotfiles/git/ignore` ;
- la description et le contenu de chaque `~/.claude/skills/*/SKILL.md` ;
- les plugins activés (`enabledPlugins`) et, pour superpowers, ses skills qui commitent ou créent des worktrees.

Vérifier aussi : `find ~/.claude/projects -type d -name memory | wc -l` vaut `0`, et `autoMemoryEnabled` vaut `false` dans `~/.claude/settings.json`.

Rendre un tableau : type (doublon, contradiction, périmé, mal rangé), fichiers et lignes, proposition. Ne rien corriger sans l'accord de Peter, point par point.

## Erreurs courantes

| Erreur | À la place |
|---|---|
| Écrire une règle après un incident isolé | Attendre qu'il revienne, sauf erreur coûteuse et irréversible |
| Recopier une règle du global dans le CLAUDE.md d'un dépôt perso | Le projet ne dit que ce qui diffère |
| Écrire la règle puis demander | Proposer, attendre l'OK, puis écrire |
| Une phrase « ne fais jamais X » alors qu'un réglage peut l'empêcher | `deny`, `ask` ou gitignore |
| Raconter l'incident dans la règle | Le principe et sa raison, sans date |
| Écrire dans `~/.claude/projects/*/memory/` | Jamais : proposer une ligne avec ce skill |
