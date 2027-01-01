# Home Assistant configuration

Configuration Home Assistant sous forme de fichiers unitaires, assemblés par `build.sh` puis déployés par le CI (`.github/workflows/build_deploy.yml`). Ne jamais modifier `build/` : il est régénéré et ignoré par git.

## Conventions de nommage

- **Script** : l'id est le nom du fichier sans `.yaml` (`build.sh` fait `basename`). `src/scripts/lighting/synchronized_lights_toggle.yaml` devient `script.synchronized_lights_toggle`. Le dossier n'a aucune incidence sur l'id, et il n'existe pas de champ `id:` dans un script.
- Les scripts définis dans `packages/*.yaml` ont pour id leur clé sous `script:`.
- Renommer un script impose de mettre à jour tous les appelants : `src/automations/`, `blueprints/`, `src/packages/` et les autres scripts. `build.sh` échoue si un `script.<id>` référencé n'existe pas (hors `turn_on`, `turn_off`, `toggle`, `reload`).
- **Automations et scenes** : chaque fichier est un seul élément de liste (`build.sh` ajoute le `- `). Aucun id n'est dérivé du nom du fichier. Chaque automation porte un `id:` explicite, en snake_case, égal au nom du fichier : sans lui, HA n'enregistre pas ses traces.
- Noms de fichiers en anglais, en snake_case. L'`alias` et les descriptions restent en français.

## Structure

- `src/` : tout ce qui est assemblé par `build.sh` puis déployé (`configuration.yaml`, `automations/`, `scripts/`, `scenes/`, `themes/`, `packages/`).
- `src/automations/`, `src/scripts/`, `src/scenes/` : un fichier par élément, regroupés par thème.
- `src/packages/` : copié tel quel, pour ce qui doit rester groupé (helpers + scripts associés).
- `build.sh` assemble `src/automations/`, `src/scripts/` et `src/scenes/` dans `generated/` (chargé par les clés `automation generated:`, `script generated:` et `scene generated:` de `configuration.yaml`), **pas** dans `automations.yaml`, `scripts.yaml` et `scenes.yaml`. Ces trois fichiers appartiennent à Home Assistant, qui y enregistre ce qui est créé depuis l'interface (dont les automations issues d'un blueprint). Le CI ne les déploie jamais : ne pas revenir là-dessus, chaque déploiement effacerait ce que l'interface y a écrit. Pas de package non plus : en fusionnant un package, HA supprime les dictionnaires vides des scripts (`boolean: {}`).
- `blueprints/` : versionné ici mais **jamais déployé par le CI** (dossier géré par HA, import via l'UI). Après une modification, le blueprint doit être ré-importé dans HA à la main.

## Mode de l'appartement

`input_select.apartment_mode` (`Jour` / `Nuit`) et ses réglages (intensités, heures) sont définis dans `src/packages/apartment_mode.yaml`.

- **Vers Nuit** : `script.good_night`, ou l'automation `apartment_night_start` à l'heure réglée.
- **Vers Jour** : uniquement `script.apartment_wake_up`, appelé par `motion_lights` (mouvement) et `synchronized_lights_toggle` (allumage au bouton). C'est lui qui décide selon l'heure.
- **Effet** : `script.natural_light` remplace sa courbe par des valeurs fixes en Nuit, et `natural_light_live_update` ne fait rien. Un nouvel appelant déclenché par un mouvement doit passer `motion: true`.
- **Pas d'`initial:`** sur ces helpers : HA réappliquerait la valeur à chaque redémarrage. Les valeurs de départ sont posées une seule fois par l'automation `apartment_mode_defaults`.

## Vérifier

`./build.sh` génère `build/` et contrôle les références de scripts. Le CI enchaîne avec `check_config` de Home Assistant.

## CI

`.github/workflows/build_deploy.yml` filtre par chemins (job `changes`) : le build ne tourne que si `src/`, `blueprints/`, `build.sh` ou le workflow changent, et le déploiement que si `src/` ou `build.sh` changent. Un `workflow_dispatch` force les deux. Tout nouveau dossier déployé doit vivre sous `src/`, sinon il ne déclenche rien.

## Workflow de développement

Obligatoire pour toute modification de code. Gclems demande explicitement l'utilisation de sous-agents, ainsi que la création et la fusion des pull requests, selon ces étapes.

La session principale orchestre et ne code pas elle-même. Un sous-agent, lui, fait seulement le rôle qu'on lui a confié et ne délègue pas.

1. Créer une branche depuis `main` à jour.
2. Lancer un agent « développeur » : il lit les conventions du projet, écrit le code et les tests, passe les vérifications ci-dessous, committe, pousse et crée la pull request si elle n'existe pas.
3. Lancer un agent « reviewer », qui ne modifie jamais le code : il relit la pull request selon les conventions de ce fichier. Il contrôle aussi les bugs, la sécurité et les tests, puis publie un seul commentaire par tour : `CHANGEMENTS DEMANDÉS` (fichier:ligne, problème, correction) ou `APPROUVÉ` (SHA relu).
4. Transmettre les retours au développeur, puis revenir en 3. Après 5 tours sans accord, s'arrêter et demander à Gclems d'arbitrer.
5. Une fois le dernier commit approuvé et la CI verte, fusionner ce commit précis : `gh api -X PUT repos/gclems/home-assistant-blueprints/pulls/<numéro>/merge -f merge_method=squash -f sha=<SHA approuvé>`.

Si GitHub refuse la fusion, ne pas contourner la protection de `main` : prévenir Gclems. Si `gh pr` est refusé (sessions cloud), passer par `gh api`.

**Vérifications :** `./build.sh`. Le `check_config` de Home Assistant tourne dans la CI.

**Après la fusion :** un changement dans `src/` ou `build.sh` est déployé sur Home Assistant. Un blueprint modifié doit être ré-importé à la main : le signaler à Gclems.
