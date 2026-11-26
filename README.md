# Home Assistant Blueprints

Home Assistant blueprints for the krysdom home.

## Blueprints

- `light-switches/mirror-tuya-switches.yaml` — **Mirror Tuya Switches**: keeps two
  Tuya devices (switch or light entities) in sync. Turning one on/off immediately
  mirrors the state to the other; a template condition prevents a feedback loop
  between the two triggers.
- `light-switches/ensure-localtuya-switch-timespan.yaml` — **Ensure LocalTuya
  Switch State By Time Window**: keeps a LocalTuya switch on inside a configured
  time window and off outside it.
- `light-switches/turn-on-entity-by-timeframes.yaml` — **Turn On Entity By
  Multiple Timeframes**: turns an entity on at a per-timeframe minute interval
  (up to 3 timeframes), optionally turning it off again after a runtime.

## Importing a blueprint

1. In Home Assistant, go to **Settings → Automations & Scenes → Blueprints**.
2. Click **Import Blueprint**.
3. Paste the URL of the raw blueprint file (e.g. from this repo on GitHub) or a
   local path, then confirm.
4. Create an automation from the imported blueprint, fill in its inputs (e.g. the
   two Tuya entities for Mirror Tuya Switches), and save.
