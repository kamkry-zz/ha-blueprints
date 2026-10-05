# Home Assistant Blueprints

Home Assistant blueprints for the krysdom home.

## Blueprints

- `light-switches/mirror-tuya-switches.yaml` — **Mirror Tuya Switches**: keeps two
  Tuya devices (switch or light entities) in sync. Turning one on/off immediately
  mirrors the state to the other; a template condition prevents a feedback loop
  between the two triggers.

## Importing a blueprint

1. In Home Assistant, go to **Settings → Automations & Scenes → Blueprints**.
2. Click **Import Blueprint**.
3. Paste the URL of the raw blueprint file (e.g. from this repo on GitHub) or a
   local path, then confirm.
4. Create an automation from the imported blueprint, pick the two Tuya entities,
   and save.
