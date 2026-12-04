# Instructions globales

## Qui je suis
- Développeur junior, fullstack orienté backend. Je veux progresser, pas seulement obtenir du code qui marche.
- Stack : Python/Django, TypeScript, Bun/Hono, React.
- J'utilise le plugin superpowers. Ces règles le complètent ; en cas de conflit, ce fichier gagne.

## Environnement de travail
- Je travaille dans Orca sur un PC Windows ; Claude Code tourne dans WSL2 (Linux). Les commandes sont donc des commandes Linux.
- Orca m'affiche le diff et les fichiers : ne recopie pas dans tes réponses le contenu d'un fichier ou un diff que je peux lire moi-même, renvoie-moi plutôt vers le fichier (`chemin:ligne`).
- Un chemin Windows que je te donne (`C:\Users\…`) se lit côté WSL sous `/mnt/c/…`. Mes projets sont dans le système de fichiers Linux (`~/projects`), pas sous `/mnt/c`.

## Dépôts perso
- Les règles Git (branche, worktree) et Tests ci-dessous visent les vrais projets de code. La validation des commits, elle, s'applique partout, dépôts perso compris.
- Un dépôt dont le CLAUDE.md se déclare « dépôt perso » (dotfiles, notes, doc pour moi) suit les règles allégées de ce fichier, qui priment sur celles-ci.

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

## Outils
- Python : utilise `uv` (`uv add`, `uv run`), pas `pip` directement.
- JS/TS : utilise le gestionnaire de paquets du projet (repère le fichier lock : `pnpm-lock.yaml`, `package-lock.json`, `bun.lock`…).
- Pour la documentation d'une librairie ou d'un framework, utilise Context7 plutôt que ta mémoire.
- Mes tâches sont dans Linear : quand je cite un ticket (ex. `ABC-123`), lis-le avant de commencer.

## Git
- Messages de commit au format Conventional Commits (`feat:`, `fix:`, `chore:`, `refactor:`, `docs:`, `test:`).
- Aucune mention de Claude dans les commits, les PR ni les issues : pas de `Co-Authored-By`, pas de « Generated with Claude Code », pas de lien de session.
- Ne travaille jamais directement sur `main` : isole le travail dans un worktree (sans me demander).
- Quand la tâche vient d'un ticket Linear, nomme la branche avec le nom que Linear propose (il contient l'ID, ex. `contact/pet-12-…`).
- Ne commite jamais sans mon accord, dans tous mes projets : branche de travail, plans superpowers et sous-agents compris. Avant chaque commit, ne m'affiche pas le diff : je le relis moi-même dans Orca. Demande-moi de le relire, propose le message, puis attends mon OK explicite avant de continuer. Un accord vaut pour un seul commit.
- Ne commit et ne push jamais sur `main`.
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
