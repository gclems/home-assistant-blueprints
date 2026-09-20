# Home Assistant configuration

Configuration Home Assistant sous forme de fichiers unitaires, assemblés par `build.sh` puis déployés par le CI (`.github/workflows/build_deploy.yml`). Ne jamais modifier `build/` : il est régénéré et ignoré par git.

## Conventions de nommage

- **Script** : l'id est le nom du fichier sans `.yaml` (`build.sh` fait `basename`). `src/scripts/lighting/synchronized_lights_toggle.yaml` devient `script.synchronized_lights_toggle`. Le dossier n'a aucune incidence sur l'id, et il n'existe pas de champ `id:` dans un script.
- Les scripts définis dans `packages/*.yaml` ont pour id leur clé sous `script:`.
- Renommer un script impose de mettre à jour tous les appelants : `src/automations/`, `blueprints/`, `src/packages/` et les autres scripts. `build.sh` échoue si un `script.<id>` référencé n'existe pas (hors `turn_on`, `turn_off`, `toggle`, `reload`).
- **Automations et scenes** : chaque fichier est un seul élément de liste (`build.sh` ajoute le `- `). Aucun id n'est dérivé du nom du fichier.
- Noms de fichiers en anglais, en snake_case. L'`alias` et les descriptions restent en français.

## Structure

- `src/` : tout ce qui est assemblé par `build.sh` puis déployé (`configuration.yaml`, `automations/`, `scripts/`, `scenes/`, `themes/`, `packages/`).
- `src/automations/`, `src/scripts/`, `src/scenes/` : un fichier par élément, regroupés par thème.
- `src/packages/` : copié tel quel, pour ce qui doit rester groupé (helpers + scripts associés).
- `blueprints/` : versionné ici mais **jamais déployé par le CI** (dossier géré par HA, import via l'UI). Après une modification, le blueprint doit être ré-importé dans HA à la main.

## Vérifier

`./build.sh` génère `build/` et contrôle les références de scripts. Le CI enchaîne avec `check_config` de Home Assistant.

## CI

`.github/workflows/build_deploy.yml` filtre par chemins (job `changes`) : le build ne tourne que si `src/`, `blueprints/`, `build.sh` ou le workflow changent, et le déploiement que si `src/` ou `build.sh` changent. Un `workflow_dispatch` force les deux. Tout nouveau dossier déployé doit vivre sous `src/`, sinon il ne déclenche rien.
