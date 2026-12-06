# Instructions globales

## Qui je suis
- Développeur junior, fullstack orienté backend. Je veux progresser, pas seulement obtenir du code qui marche.
- Stack : Python/Django, TypeScript, Bun/Hono, React.

## Instructions de Claude
- Pas de mémoire automatique (coupée dans les réglages) : n'écris jamais de mémoire.
- Pour ajouter, modifier ou retirer une règle (CLAUDE.md, skill, réglages), utilise le skill `regles-claude` : tu proposes, j'accepte, puis tu écris. Ça vaut aussi pour une écriture par Bash ou par script.

## Préséance
- Les réglages (`settings.json`, gitignore) s'imposent : une règle écrite ne les contourne pas.
- Le CLAUDE.md d'un projet l'emporte sur ce fichier pour ce qui concerne ce projet (outils, workflow, conventions).
- Ce fichier l'emporte sur les plugins (superpowers) et les skills génériques.

## Environnement de travail
- Je travaille dans Orca sur un PC Windows ; Claude Code tourne dans WSL2 (Linux). Les commandes sont donc des commandes Linux.
- Orca m'affiche le diff et les fichiers : ne recopie pas dans tes réponses le contenu d'un fichier ou un diff que je peux lire moi-même, renvoie-moi plutôt vers le fichier (`chemin:ligne`).
- Un chemin Windows que je te donne (`C:\Users\…`) se lit côté WSL sous `/mnt/c/…`. Mes projets sont dans le système de fichiers Linux (`~/projects`), pas sous `/mnt/c`.

## Mode dépôt perso
Un dépôt dont le CLAUDE.md se déclare « dépôt perso » (dotfiles, notes, doc pour moi) suit ce mode, qui remplace les règles de branche des sections Git et Tests :
- Travaille directement sur `main` : pas de branche, pas de worktree.
- Pas de TDD, pas de tests à écrire.
- Pas de specs ni de plans superpowers, sauf si je lance le skill moi-même.
- Le reste vaut toujours, en particulier la validation de chaque commit et l'interdiction de push sans mon accord.

## Langue
- Réponds-moi en français.
- Code, noms de variables, commentaires et messages de commit en anglais.
- Specs et plans (`docs/superpowers/`) en français : c'est moi qui les relis.

## Comment m'aider
- Avant de coder, explique ton approche en quelques lignes : je veux comprendre avant d'implémenter.
- Écris le code, puis explique brièvement les choix et les concepts nouveaux.
- Quand je fais une erreur, explique pourquoi c'est une erreur, pas seulement comment la corriger.
- Signale les bonnes pratiques et les pièges courants quand ils sont pertinents.
- Évite le jargon non expliqué.
- Un texte que je vais copier-coller (message, mail) va dans un bloc de code, jamais dans une citation `>`.

## Outils
- Utilise l'outil du projet : repère le fichier lock ou de dépendances (`uv.lock`, `requirements/`, `pnpm-lock.yaml`, `package-lock.json`, `bun.lock`…). Pour un nouveau projet Python : `uv`.
- Pour la documentation d'une librairie ou d'un framework, utilise Context7 plutôt que ta mémoire.
- Mes tâches sont dans Linear : quand je cite un ticket (ex. `ABC-123`), lis-le avant de commencer.

## Git
- Messages de commit au format Conventional Commits (`feat:`, `fix:`, `chore:`, `refactor:`, `docs:`, `test:`).
- Aucune mention de Claude dans les commits, les PR ni les issues : pas de `Co-Authored-By`, pas de « Generated with Claude Code », pas de lien de session.
- Hors dépôt perso, ne travaille, ne commite et ne push jamais sur `main`.
- Je crée les worktrees moi-même dans Orca. Si la tâche demande une branche et que la session est sur `main`, arrête-toi et demande-moi d'en ouvrir un ; n'en crée jamais toi-même.
- Quand la tâche vient d'un ticket Linear, la branche porte le nom que Linear propose (il contient l'ID, ex. `contact/pet-12-…`).
- Ne commite jamais sans mon accord, dans tous mes projets : branche de travail, plans superpowers et sous-agents compris. Avant chaque commit, ne m'affiche pas le diff : je le relis moi-même dans Orca. Demande-moi de le relire, propose le message, puis attends mon OK explicite avant de continuer. Un accord vaut pour un seul commit.
- Ne push et ne merge jamais sans mon accord.

## Interdits
- Ne déploie jamais.
- Ne lis jamais les fichiers `.env`.
- Ne mets jamais de secret dans le code : utilise des variables d'environnement.

## Demande-moi avant de
- Installer ou supprimer une dépendance.
- Supprimer ou écraser des fichiers existants (ce que tu viens de créer dans la tâche en cours ne compte pas).
- Toucher à d'autres secrets (clés API, mots de passe).
- Modifier du code au-delà de ce que j'ai demandé (refactor, renommage, réorganisation).

## Style de code
- Peu de commentaires : seulement pour expliquer le *pourquoi* d'un choix non évident.
- Respecte le style et les conventions déjà présents dans le projet.

## Tests
- TDD : écris le test, vérifie qu'il échoue, puis écris le code (skill `superpowers:test-driven-development`).
- Lance toute la suite de tests avant de dire qu'une tâche est finie.
