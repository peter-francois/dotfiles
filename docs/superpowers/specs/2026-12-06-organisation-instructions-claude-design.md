# Organisation des instructions Claude

Date : 2026-12-06

## Intention

Tout ce qui guide Claude chez moi (réglages, CLAUDE.md global et de projet, skills, plugins, mémoires) doit former un ensemble clair : chaque règle a une seule place, deux sources ne se contredisent jamais, et rien ne s'ajoute à mes instructions sans mon accord.

Pourquoi : des mémoires s'ajoutent toutes seules, sans que je les voie. L'état des lieux du 2026-12-06 a trouvé 14 mémoires sur 5 projets, dont plusieurs contredisent mes CLAUDE.md (worktrees, mention de Claude dans les commits, Notion pour Télétoutou) ou sont rangées dans le mauvais projet. Les règles sur les CLAUDE.md eux-mêmes ne sont écrites nulle part, d'où des doublons (le bloc « dépôt perso » copié dans trois dépôts) et des contradictions (global « utilise uv » contre leatherwork en pip).

## Objectifs

- Plus aucune mémoire automatique : Claude ne lit ni n'écrit le dossier de mémoire.
- Une carte écrite des couches d'instructions : ce qui va où, qui l'emporte, comment vérifier.
- Toute nouvelle règle passe par une procédure : recherche de doublons et de contradictions, proposition, mon accord.
- Les contradictions trouvées le 2026-12-06 sont résolues.
- Les garanties importantes sont appliquées par les réglages, pas seulement écrites.

## Non-objectifs

- Revoir le fond des skills de candidature (`career/skills/`) ou du skill `coach`, au-delà de la description de `coach`.
- Toucher à `teletoutou/CLAUDE.md` : fichier d'équipe, cohérent avec le reste.
- Toucher à `references/` (dépôts de référence d'autres personnes).
- La mémoire Notion (connecteur) : hors de Claude Code.

## Anti-objectifs

Ce serait un échec, même si tout « marche », si :
- une règle existe à deux endroits, ou le global grossit au point d'être relu en diagonale ;
- Claude peut à nouveau écrire une règle durable sans que je l'aie validée ;
- je ne sais plus où chercher pour comprendre pourquoi Claude a fait quelque chose.

## Contraintes

- Orca réécrit `~/.claude/settings.json` à son démarrage : un réglage durable vit dans `dotfiles/claude/settings.json` et s'applique avec `install.sh` (qui lance `claude/merge-settings.py`).
- `install.sh` lie déjà chaque dossier de `dotfiles/claude/skills/` vers `~/.claude/skills/`.
- `teletoutou/CLAUDE.md` est partagé avec l'équipe : mes préférences n'y vont pas.
- `leatherwork-in-traveling-db` est public et son CLAUDE.md est en anglais.
- Chaque commit, dans chaque dépôt, attend mon accord explicite. Leatherwork est un vrai projet : pas de travail sur `main`, c'est moi qui crée le worktree dans Orca.

## Approches pour la carte des couches

| Approche | Pour | Contre |
|---|---|---|
| A. Section dans le global | Lue à chaque session | Le global grossit, mélange « comment je travaille » et « comment ma config est rangée » |
| B. Document dans dotfiles importé par le global | Texte séparé, lisible comme une doc | Même coût de chargement que A |
| **C. Skill dédié + deux lignes d'ancrage dans le global** | Rien n'est chargé tant qu'on ne touche pas à une règle ; la procédure peut être détaillée | Le skill pourrait ne pas se déclencher : l'ancrage dans le global sert à l'éviter |

Choisie : **C** (décision de Peter).

## Décisions

Prises par Peter :
- Approche C, skill `regles-claude`.
- Mémoire automatique coupée, toutes les mémoires supprimées sans archive. On repart de zéro : une règle gagne sa place en revenant.
- Deux exceptions reprises des mémoires : « jamais de faille de sécurité dans le dépôt public » dans le CLAUDE.md de leatherwork, « texte à copier dans un bloc de code » dans le global.
- Worktrees : c'est Peter qui les crée dans Orca. Si une tâche demande une branche et que la session est sur `main`, Claude s'arrête et le lui demande.
- Leatherwork n'est pas en mode coaching.

Choix de Claude, que Peter peut corriger :
- Le principe « rien sans mon accord » vaut pour tout fichier d'instructions, pas seulement la mémoire, avec une garantie technique (règles `ask`, voir plus bas).
- Superpowers reste installé ; la carte dit que mon global l'emporte et liste ce qui ne s'applique pas.
- Les contradictions de préséance (uv contre pip) se règlent par une règle de préséance, pas cas par cas.

## Conception

### 1. Couper la mémoire

- Ajouter `"autoMemoryEnabled": false` à `dotfiles/claude/settings.json`, puis lancer `merge-settings.py` (ou `install.sh`). Avec `false`, Claude Code ne lit ni n'écrit le dossier de mémoire (doc Claude Code, réglage `autoMemoryEnabled`).
- Supprimer tous les dossiers `~/.claude/projects/*/memory/` (vides compris), sans archive : on repart de zéro.

### 2. Garanties dans les réglages

Dans `dotfiles/claude/settings.json`, ajouter en `ask` :
- `Edit(//**/CLAUDE.md)` : tout CLAUDE.md, y compris le global via le lien.
- `Edit(~/projects/dotfiles/claude/**)` : la source versionnée du global, des réglages et du skill `regles-claude`.
- `Edit(//**/.claude/settings*.json)` : les réglages de projet.

Choix de Claude : ne pas couvrir tout `.claude/**` (le mode plan écrit ses fichiers dans `~/.claude/plans`, chaque plan déclencherait une confirmation) ni tous les dossiers `skills/` (les skills de career sont du contenu que je travaille souvent avec Claude).

Les commits ne reçoivent pas de règle `ask` : je les ai retirées le 2026-11-26 (commit `492ad1a`) parce qu'elles doublaient la validation écrite dans le CLAUDE.md. `career/.claude/settings.local.json` (non versionné, ignoré par mon `.gitignore` global) reste inchangé.

Une règle `Edit(path)` couvre Write et Edit, et les redirections Bash comme `>` et `tee` (doc Claude Code). Elle ne couvre pas un script qui écrit lui-même un fichier (`sed -i`, Python) : c'est une limite connue, la règle écrite dans le global la complète.

À vérifier pendant la mise en œuvre : qu'une règle `ask` de mes réglages utilisateur l'emporte bien sur un `allow` de projet, et qu'elle déclenche une confirmation en mode auto. Tester chaque motif sur un vrai fichier.

### 3. Le CLAUDE.md global (`dotfiles/claude/CLAUDE.md`)

- **Nouvelle section « Instructions de Claude »** (l'ancrage) : pas de mémoire automatique ; toute règle à ajouter, modifier ou retirer passe par le skill `regles-claude` et mon accord.
- **Nouvelle section « Préséance »** : les réglages s'imposent ; le CLAUDE.md d'un projet l'emporte sur le global pour ce qui concerne ce projet (outils, workflow, conventions) ; le global l'emporte sur les plugins et les skills génériques.
- **Section « Dépôts perso » réécrite** : elle définit une seule fois le mode dépôt perso (travail direct sur `main`, pas de worktree, pas de TDD, pas de specs ni de plans superpowers sauf si je les lance, commit proposé puis attente de mon accord, jamais de push sans accord). Un dépôt perso se déclare en une ligne dans son CLAUDE.md.
- **Git** : remplacer « isole le travail dans un worktree (sans me demander) » par la décision Orca (je crée le worktree, Claude s'arrête et me le demande).
- **Outils** : « Python : uv » devient « utilise l'outil du projet (repère `uv.lock`, `requirements/`…) ; uv pour un projet neuf ».
- **Comment m'aider** : ajouter la règle du bloc de code pour tout texte que je vais copier-coller.

### 4. Les CLAUDE.md de projet

- `career`, `progression`, `dotfiles` : remplacer les blocs « Ce qui change » / « Ce qui reste valable » par la ligne « Dépôt perso : voir le mode dépôt perso du global », et ne garder que ce qui leur est propre (career : dépôt privé avec données personnelles ; dotfiles : secrets).
- `dotfiles/CLAUDE.md` : mettre à jour « Structure » (`claude/skills/`, `docs/`).
- `leatherwork-in-traveling-db/CLAUDE.md` : ajouter dans « Hard rules », en anglais, que le dépôt est public et qu'aucune faille non corrigée (audit, liste de vulnérabilités, point faible avec son emplacement) ne doit être commitée, poussée ou mise dans une PR ; elle reste dans Linear ou en local. Ce changement passe par un worktree que je crée dans Orca, puis une PR.
- `teletoutou/CLAUDE.md` : inchangé.

### 5. Le skill `coach`

Retirer « (Leatherwork, Fait un IA) » de la description dans `progression/skills/coach/SKILL.md` : un projet passe en mode coaching seulement si son CLAUDE.md le dit.

### 6. Le skill `regles-claude`

Emplacement : `dotfiles/claude/skills/regles-claude/SKILL.md`, en français, lié par `install.sh`. Construit avec le skill `superpowers:writing-skills`.

Déclenchement : ajouter, modifier ou retirer une règle pour Claude, que je le demande ou qu'une session découvre une leçon ; audit de la configuration à ma demande.

Contenu :
- **Carte des couches** : pour chaque couche, son rôle, ce qui y va, ce qui n'y va pas.

  | Couche | Rôle |
  |---|---|
  | Réglages (`dotfiles/claude/settings.json`, `.claude/settings*.json`) | Ce qui doit être garanti : permissions, attribution, mémoire |
  | Global (`dotfiles/claude/CLAUDE.md`) | Qui je suis et comment je travaille partout |
  | Projet (`<projet>/CLAUDE.md`) | Les faits du projet et ce qui diffère du global |
  | Skills | La procédure d'une tâche précise |
  | Plugins | Ce qu'ils imposent, et ce que le global écarte |
  | Mémoire | Rien : coupée |

- **Préséance** : la même que dans le global, avec un renvoi vers lui pour éviter le doublon.
- **Procédure d'ajout** : identifier la couche ; chercher la règle et son contraire dans toutes les sources ; si elle existe, proposer de modifier l'existante plutôt que d'ajouter ; formuler une règle-principe (le pourquoi), pas un symptôme daté ; me proposer la ligne et l'endroit ; écrire seulement après mon accord.
- **Critère d'entrée** : une règle gagne sa place quand le problème revient, ou quand une seule erreur coûte cher et ne se rattrape pas.
- **Audit** : lire toutes les sources (global, CLAUDE.md de `~/projects/*` hors `references/`, réglages utilisateur et de projet, descriptions et contenus des skills de `~/.claude/skills/`, plugins activés, dossiers de mémoire qui doivent être vides) ; rendre la liste des doublons, contradictions et règles périmées ; ne rien modifier sans mon accord.
- **Superpowers** : ce que le global écarte. `using-git-worktrees` ne crée jamais de worktree (décision Orca). Les commits prévus par `writing-plans`, `executing-plans`, `subagent-driven-development` et `finishing-a-development-branch` attendent mon accord un par un. Les specs et plans ne s'écrivent dans un dépôt perso que si je lance le skill.

### 7. Nettoyage

`leatherwork-in-traveling-db/.claude/worktrees/` ne contient qu'un dossier `logs/`, reste de l'ancienne méthode. Le regarder, puis me proposer de le supprimer.

## Ordre et commits

Un commit par dépôt et par étape, chacun avec mon accord :
1. dotfiles : mémoire coupée et règles `ask` (étapes 1 et 2), puis suppression des mémoires (hors dépôt, pas de commit).
2. dotfiles : global, `CLAUDE.md` du dépôt, skill `regles-claude` (étapes 3, 4 et 6).
3. career : `CLAUDE.md`.
4. progression : `CLAUDE.md` et description du skill `coach`.
5. leatherwork : règle de sécurité, dans un worktree Orca, puis PR.

## Vérification

- Une nouvelle session dans un projet ne charge aucune mémoire, et le dossier `memory/` ne réapparaît pas après une session de travail.
- Une modification d'un CLAUDE.md ou d'un skill déclenche une confirmation, en mode normal et en mode auto.
- `install.sh` relancé deux fois de suite ne change rien la seconde fois.
- Un audit avec `regles-claude` sur la configuration finale ne trouve ni doublon ni contradiction.

## Laissé au constructeur

- La formulation exacte des lignes ajoutées, dans le style des fichiers existants.
- Les motifs `ask` exacts, ajustés après les tests de l'étape 2.
