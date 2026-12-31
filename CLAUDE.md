# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# General rules
1. Don’t assume. Don’t hide confusion. Surface tradeoffs.
2. Minimum code that solves the problem. Nothing speculative.
3. Touch only what you must. Clean up only your own mess.
4. Define success criteria. Loop until verified.

## Project Overview

This is a Home Assistant configuration repository for a Norwegian cabin called **Tjukktømmern**. It manages lighting (Eaton xComfort + Zigbee), climate (Daikin heat pump, Sensibo, Netatmo), security (Verisure alarm), outdoor frost protection (varmekabel), and cabin arrival/departure heating control.

## Viktig dokumentasjon
Arkitekturbeslutninger er dokumentert som ADR-er:
- [ADR-0001: Tidsbasert forhåndsstyring av oppvarming](doc/adr/ADR-0001-oppvarming-forhåndsstyring.md)
- [ADR-0002: Frostsikring av bod](doc/adr/ADR-0002-frostsikring-bod.md)

## Validation & Maintenance Commands

```bash
# Validate xComfort local addon structure before deploying
bash validate_xcomfort_addon.sh

# Export addon state and push to git (run manually on the HA host — no cron job is active)
bash tools/export_addons.sh
```

There is no build/lint/test pipeline — Home Assistant validates configuration at startup. The only way to verify YAML correctness is via the HA Developer Tools > YAML validation in the UI, or by restarting Home Assistant.

## Git Workflow

This repo is edited from two places: this machine and the HA host (`/config`). Always sync before editing:

```bash
git pull --rebase
# ... make changes ...
git add <files>
git commit -m "..."
git push
```

If push is rejected, run `git pull --rebase` first.

**Nothing is pushed automatically from the HA host.** Changes saved in the HA UI (scene editor, automation editor, etc.) are written to `scenes.yaml` / `automations.yaml` in `/config` and stay uncommitted there until committed by hand. Before running `git pull` on the HA host, run `git status` in `/config` and commit + push any UI changes first — otherwise the pull may fail or the UI changes may be lost. Commits made on the HA host use the author `trond@hagesaeter.com`.

Old `addons snapshot …` commits in git log (last one September 2025) came from `tools/export_addons.sh` run inside the SSH add-on — ignore them.

### Activating changes on the HA host

| Changed | After `git pull` |
|---|---|
| `lovelace/` | Three-dot menu in the dashboard → *Oppdater* (forces re-read), or `touch lovelace/hytte/tjukktommern.yaml` and reload the page |
| `automations.yaml`, `scripts.yaml`, `scenes.yaml` | Developer Tools > YAML reload |
| `packages/`, `configuration.yaml` | Restart HA (safest) |

HA caches YAML dashboards and only checks the modification time of the main file (`tjukktommern.yaml`), not files pulled in with `!include`. A change only in `oppholdsrom.yaml` or `temperatur_innstillinger.yaml` is therefore **not** picked up by a browser refresh, an app restart or the YAML reload buttons.

## Architecture

### Configuration Layout

| File / Directory | Purpose |
|---|---|
| `configuration.yaml` | Main HA config: platform setup, HTTP, template sensors (system versions, outdoor temps), package includes |
| `automations.yaml` | All automations (light triggers, alarm reactions, MQTT buttons) |}
| `scripts.yaml` | Reusable scripts: all-lights-off with xComfort retries, scene restoration, cabin arrival/departure heating control |
| `scenes.yaml` | Lighting scenes per room (~1300 lines, Norwegian room names) |
| `packages/` | Self-contained feature packages loaded via `homeassistant.packages` |
| `lovelace/hytte/` | YAML-mode Lovelace dashboards (main: `tjukktommern.yaml`) |
| `addons_local/` | Local custom HA addons (xComfort bridge) |
| `xcomfort_datapoints.yaml` | Eaton xComfort device ID ↔ entity mapping |
| `zigbee2mqtt/` | Zigbee2MQTT broker config and device database |

### What Is NOT Tracked

HACS-managed components are excluded from git — they are updated automatically by HACS:
- `custom_components/hacs/`
- `custom_components/daikin_onecta/`
- `custom_components/google_assistant_sdk_custom/`

Also excluded: `.HA_VERSION`, `.cache/`, `.ha_run.lock`, databases, logs.

### Norwegian Room Names

Scenes and entities use Norwegian names. Key rooms:
- **Stue** — living room
- **Kjøkken** — kitchen
- **Spisestue** — dining room
- **Gang** — hallway
- **Vindfang** — entryway/mudroom
- **Oppholdsrom** — common area (spanning multiple rooms)
- **Bod** — storage room
- **Bad** — bathroom
- **Vaskerom** — laundry room

### Packages

Files in `packages/` are complete, self-contained feature slices — each defines `input_number`, `template` sensors, and `automation` blocks together.

**Never use `initial:` on helpers.** `initial:` overwrites the value on every HA restart, so anything adjusted from the dashboard (e.g. the sliders in `temperatur_innstillinger.yaml`) would silently revert. Without it, HA restores the last value from recorder.

| Package | Purpose |
|---|---|
| `zigbee_offline_watchdog.yaml` | Monitors Zigbee devices by label `zigbee_watchlist`, sends persistent + mobile alerts — only when the number of silent devices changes (incl. an "all back" message), not repeatedly while the same device stays silent. Unavailable entities count as silent (age from `last_updated`), so a Z2M/MQTT outage is reported instead of giving a false "all back". |
| `varmekabel.yaml` | Controls outdoor frost protection heating cable (heat pump drainage) via `switch.ute_varmekabel_varmepumpe` based on outdoor temperature. Thresholds configurable via `input_number.varmekabel_temp_pa` (+2°C) and `input_number.varmekabel_temp_av` (+4°C). Locks cable ON if `sensor.ute_netatmo_korr` becomes unavailable. Re-evaluates when the switch comes back from `unavailable` (a threshold crossing while the switch was gone would otherwise be missed). The on command is re-checked hourly (xx:07) in case it was lost. `varmekabel_netatmo_varsel` notifies when the outdoor temperature has been gone for 30 min and when it is back. |
| `hytte_avreise.yaml` | Varmestyring for hytta — se [ADR-0001](doc/adr/ADR-0001-oppvarming-forhåndsstyring.md). Definerer `input_select.hytte_status` (ledig/planlagt/ankommet) og alle `input_number`/`input_datetime`-hjelpere. Scripts lever i `scripts.yaml`. Ingen `initial:` — tilstand gjenopprettes fra recorder. `varmevakt_tom_hytte` varsler når Daikin eller en Mill-ovn har vært av/utilgjengelig i 30 min mens status er `ledig`/`planlagt` (gjentas kl. 09) — den slår ikke på noe selv. |
| `leselamper.yaml` | Marks each reading lamp in Stue (`input_boolean.leselampe_*_tent_av_scene`) when it is lit by a scene. Daytime "Normal" (`script.lys_stue_dag`) turns off only marked lamps, so lamps turned on deliberately stay on. The lamps are therefore **not** in `scene.stue_dag` – do not add them back in the scene editor. A new scene that turns the lamps on must be added to the list in the package. |
| `bod_frostvakt.yaml` | Frostsikring av bod — se [ADR-0002](doc/adr/ADR-0002-frostsikring-bod.md). Slår bereder **på** uavhengig av status: ved terskelkryssing, ved oppstart, 1 min etter at status blir `ledig` (fanger kald bod ved avreise) og stille hver time kl. xx:17 så lenge boden er kald. Slår bereder **av** kun i `ledig`. To varslingsnivåer med varsellås: nivå 1 (frostvakt) gir ett varsel med bekreft-knapp (`BOD_FROSTVAKT_BEKREFT`) + én påminnelse etter 2 t; nivå 2 (`input_number.bod_frostalarm_temp`, 5 °C) gir kritisk varsel hver time til bekreftet (`BOD_FROSTALARM_BEKREFT`). Bekreftelser håndteres av `bod_frost_bekreftelse` via `mobile_app_notification_action`. Varsellåsene nullstilles når alle sensorer *med verdi* er over terskelen (en utilgjengelig sensor skal ikke holde låsen på). `bod_sensor_helse` varsler når en bod-sensor har vært uten verdi i 2 t, og når den er tilbake. Terskelentiteter: `input_number.bod_frostvakt_temp_pa` / `bod_frostvakt_temp_av`. Sensorer: `sensor.bod_temperaturmaler_temperature` og `sensor.bod_temperatur`. |
| `stue_temperatur.yaml` | Sensorfusjon for stuetemperatur (Netatmo + Sensibo Air + Sensibo romsensor), glatting/derivat og helsesjekk av Sensibo-kildene. Se [Temperature Sensor Fusion](#temperature-sensor-fusion-packagesstue_temperaturyaml). Terskel: `input_number.stue_sensibo_maks_alder`. |
| `lufting_stopp.yaml` | Stanser Daikin og Mill når verandadør (`binary_sensor.terrassedor_kjokken_apning`) og/eller inngangsdør (`binary_sensor.inngangsdor_apning`) har stått åpen i til sammen `input_number.lufting_apen_tid` minutter (default 5) uten at begge var lukket – felles nedtelling via `binary_sensor.lufting_ytterdor_apen`. `script.lufting_stans_stue` henter fersk Daikin-status, tar øyeblikksbilde (`scene.create` → `scene.lufting_for`) og stanser; modus og setpunkt gjenopprettes når begge dørene er lukket. Etter HA-omstart under lufting (øyeblikksbildet er borte) brukes `heat` via flaggene `lufting_daikin_var_pa`/`lufting_mill_var_pa`. Stans og gjenopptak kontrolleres mot climate-status, inntil 3 forsøk, og varsler hvis det ikke lykkes. Selve climate-kallene ligger i `script.lufting_kall_av/_pa` og startes med `script.turn_on`, slik at et kall som feiler eller henger ikke stopper kontrollen, og stans kan avbrytes uten å kutte et kall halvveis. Gjenopptak for stue, bad og gang ligger i `script.lufting_gjenoppta_stue/_bad/_gang` og startes av `lufting_gjenoppta_varme` når en dør går til `off`, og hvert 5. minutt (fanger dører lukket mens HA/Verisure var nede). En dørsensor uten verdi regnes som lukket først etter 15 min – ett mislykket Verisure-kall gjør alle dører `unavailable` et øyeblikk. Kommer ikke varmen i stua på etter 3 forsøk, forblir lufting aktiv, `lufting_gjenopptak_feilet` settes, og HA prøver igjen hvert 15. min (varsles én gang). Stans/eco sjekkes også når status blir `ankommet` og etter oppstart (dør som allerede er åpen). Sikom-kommandoer fra lufting går via `script.sikom_kommando` (kø, 3 s mellomrom). Etter 30 min stans sendes én påminnelse med knapp (`LUFTING_GJENOPPTA_STUE/_BAD/_GANG`), fordi Verisure-skyen kan melde en lukket dør som åpen. Sender også Sikom bad til eco (`binary_sensor.terrassedor_bad_apning`) og gang til eco (`binary_sensor.inngangsdor_apning`) — tilbake til comfort når dørene lukkes. Stans/eco krever `hytte_status = ankommet`. Viser rom-spesifikke piller på mobil via `input_boolean.lufting_aktiv/lufting_bad_aktiv/lufting_gang_aktiv`. Trykk på en pille kjører gjenopptak-scriptet – slå aldri av disse flaggene direkte, da glemmes varmen. |

### Lovelace Dashboards

`lovelace/hytte/tjukktommern.yaml` is the main dashboard. `lovelace/hytte/oppholdsrom.yaml` is the **Mobil** view (first tab) — included via `!include`. Each view must be wrapped in a `vertical-stack` card to prevent HA's desktop multi-column layout from breaking the card order.

The Mobil view contains:
- Chips row: alarm state, outdoor temperature, Yr weather, indoor CO₂ (Netatmo; yellow from 1000 ppm, red above 1500), varmekabel status (VK: På/Av/Sikker), bod temperature (only while frostvakt/frostalarm is active)
- Open doors/windows (auto-hidden when none open)
- Climate control (Daikin + temperature graph)
- Avreise/Ankomst heating control (3-state: ledig → planlagt → ankommet) with script-state-aware buttons
- Scene buttons + active lights grouped by room (Stue → Gang → Kjøkken → Spisestue → Vindfang → Bad → Soverom → Vaskerom → Bod → Utendørs) — romlabels vises kun når minst ett lys er på i rommet (tittel er del av `auto-entities` grid-kortet med `show_empty: false`)

Scene buttons use the same names everywhere: **Max / Normal / Dempet / Av** on the room tabs, and Normal / Dempet on Mobil give the same light in each room. "Normal" in a room = the `*_dag` scene (Stue: `script.lys_stue_normal`), "Dempet" = the `*_dempet` scene.

`lovelace/hytte/temperatur_innstillinger.yaml` is a separate settings tab (only visible to a specific user). It contains sliders for departure/arrival temperatures (Daikin + Mill), pre-heating lead times (Varmepumpe/Sikom/Mill), planned start times, varmekabel drainage thresholds, bod frost protection thresholds, and the Sensibo source-age threshold with the two health flags.

### Temperature Sensor Fusion (`packages/stue_temperatur.yaml`)

A virtual stue temperature sensor (`sensor.stue_temperatur_virtuell`) blends Netatmo and Sensibo with context-aware weights:
- Morning sun (7–11 AM, sun elevation > 5°): Sensibo 80% / Netatmo 20%
- Rapid heating detected (rate ≥ 1°C/h): shifts weight further to Sensibo
- Fallback to simple average when sensors diverge > 3°C
- Single-source operation: if all Sensibo sources drop out the sensor runs on Netatmo alone (and vice versa) — it only goes `unavailable` when every source is gone

**Sensibo has two temperature sources**, combined in `sensor.stue_sensibo_kombinert` (mean of the healthy ones):
- `climate.tjukktommern` (`current_temperature` attribute) — Sensibo Air control unit, mains-powered. There is no separate `sensor.*` entity for it — the AC unit's own reading is only exposed as this climate attribute.
- `sensor.tjukktommern_motion_sensor_temperatur` — Sensibo room sensor, **battery-powered**

A source counts as healthy when it has a numeric value, has **reported** (`last_reported`) within `input_number.stue_sensibo_maks_alder` (G, default 2 h), and its value has **changed** (`last_updated`) within 4 × G. `last_updated` alone gave false "source gone" alarms when the temperature stood still; `last_reported` alone would miss a value frozen in the Sensibo cloud that is still being written. Unavailable (dead battery) is caught by the numeric check. Because the freshness template uses `now()`, HA re-renders it every minute — no trigger needed.

Caveat: timestamps for the Air source are entity-level on `climate.tjukktommern`, not attribute-specific (HA doesn't have those). If the integration keeps rewriting other attributes (e.g. humidity) while `current_temperature` itself is stuck, the frozen-value check can miss it. Accepted tradeoff — no attribute-level staleness detection exists in HA templating.

The `statistics` (30 min mean) and `derivative` sensors read `sensor.stue_sensibo_kombinert`, not the room sensor directly. A source dropping out therefore causes a small step in the combined value; the 15-minute derivative window smooths it, but a large step can briefly look like `early_fire` in the weighting.

**Watchdog:** `automation stue_sensibo_helsesjekk` runs every 5 minutes and sends `notify.notify` + a persistent notification (stating the reason: no report for G h, no numeric value for G h, or same value for 4 × G h) the first time a source fails, latched via `input_boolean.stue_sensibo_air_dod` / `stue_sensibo_romsensor_dod` so it notifies once, not every 5 minutes. When the source reports again it sends a recovery notification and dismisses the persistent one. A source whose entity does not exist at all is skipped — that avoids false alarms during HA startup. Note that after an HA restart `last_updated` resets to the startup time, so a source that is *frozen but still numeric* will look healthy for one threshold period before being flagged again.

The virtual outdoor temperature (`sensor.ute_temperatur_virtuell`, still in `configuration.yaml`) is a passthrough of `sensor.ute_netatmo_korr` only — Daikin outdoor was removed because the heat pump's operation causes unreliable readings in cold weather.

### Cabin Heating Control (Avreise/Ankomst)

Design og begrunnelse: se [ADR-0001](doc/adr/ADR-0001-oppvarming-forhåndsstyring.md). Tre tilstander i `input_select.hytte_status`: `ledig`, `planlagt`, `ankommet`.

**Scripts in `scripts.yaml`:**
- `planlegg_ankomst` — validates arrival time is in the future, sets all three start datetimes upfront (Varmepumpe/Sikom/Mill), starts heating immediately if lead time has already passed, sets status to `planlagt` Status is set right after the start times, before any heating call.
- `forlat_hytta` — sets Sikom to eco; turns bereder **off only if all bod sensors with a value are above `bod_frostvakt_temp_av`** (otherwise it stays on and `bod_frostvakt_bereder_av` turns it off later — bereder is the only heat source in bod); sets Daikin+Mill to departure temps, clears all lufting flags, sets status to `ledig` Status and lufting flags are cleared **first** and running lufting/arrival scripts are stopped, so airing cannot turn heat off or back up during departure.
- `ankomst_hytta` — sets Sikom/bereder to comfort/on, sets Daikin+Mill to arrival temps, sets status to `ankommet`
- `daikin_sett_varme` — the only way arrival/departure sets Daikin: sets heat mode first (setpoint limits depend on current mode), then the setpoint, and reports whether Daikin confirmed. Call it with `script.turn_on` so a hanging cloud call does not block Mill, Sikom or the status change
- `avbryt_planlegging` — calls `forlat_hytta`, so any pre-heating that already started is reverted to sparemodus (status `ledig`, arrival time reset to next Friday)
- `varme_paa_override` — calls `ankomst_hytta` directly (override from `ledig` or `planlagt`)
- `lys_normal` — activates kveld scenes if `sun.sun` is not `above_horizon` (incl. unavailable/unknown); dagtid otherwise
- `lys_stue_normal` — same sun logic for Stue only (the "Normal" button on the Stue tab); daytime goes through `lys_stue_dag`, which also handles the reading lamps
- `lys_normal_kveld` — gang/kjøkken/spisestue/vindfang dag + stue kveld

**Scheduled start automations in `automations.yaml`:** `ankomst_varmepumpe_start`, `ankomst_sikom_start`, `ankomst_mill_start` — each triggers at its respective `input_datetime`, checks status is `planlagt`, then starts that heating system and sends a `notify.notify` push notification. Mutually exclusive with the immediate-start blocks in `planlegg_ankomst` (governed by `timer_til < offset`) — no duplicate notifications.

**At arrival time** `ankomst_tid_passert` waits 30 s (lets a lead-time-0 start finish its Sikom commands) and then calls `ankomst_hytta` if status is still `planlagt`. This is idempotent and catches up any heating source whose start was missed (HA down at its start time, or lead time 0 racing the arrival trigger).

**State persistence:** `input_select` has no `initial:` — HA restores from recorder. `ankomst_reset_default_tidspunkt` fires on HA startup (after a 2 min delay so integrations are ready) **and daily at 00:01**, and is skipped when status is `ankommet`:
- `planlagt` and arrival time past (HA was down at arrival) → calls `ankomst_hytta`
- `planlagt` and arrival in the future, on startup only → re-runs `planlegg_ankomst`, which starts any source whose start time passed during downtime (sends its "startet nå" notifications again)
- otherwise, arrival time past → resets arrival datetime to next Friday and status to `ledig`

Comparisons use `state_attr(..., 'timestamp')` against `now().timestamp()` — `as_datetime()` on an `input_datetime` state is naive and cannot be compared with `now()`.

`ankomst_ledig_rull_til_neste_fredag` fires exactly when the stored datetime passes and status is `ledig`, rolling it forward to the next Friday in real time (complements the daily reset).

**Time calculation:** Uses `state_attr('input_datetime.ankomst_tidspunkt', 'timestamp') - now().timestamp()` (epoch arithmetic) to avoid timezone ambiguity. Start datetimes use `strftime('%Y-%m-%d %H:%M:%S')` — never `isoformat()` which produces a T-separator that `input_datetime.set_datetime` cannot parse (causes 1970 epoch).

**Sikom/bereder** (underfloor heating + hot water) is controlled via `google_assistant_sdk.send_text_command` — no direct HA entity. Commands: `"set <room> to comfort/eco mode"`, `"set bereder to on/off"`. See the dedicated section below for full details.

### Sikom Underfloor Heating

Sikom is a Norwegian underfloor heating system installed in three rooms: **gang** (hallway), **bad** (bathroom), and **vaskerom** (laundry room). The hot water heater (**bereder**) is also integrated via the same Sikom system.

**Integration:** There is no native Home Assistant integration for Sikom. All control goes through `google_assistant_sdk.send_text_command` — HA sends voice commands to Google Assistant which relays them to the Sikom system. This means:
- HA cannot read the current Sikom state (no feedback/sensor)
- Commands are fire-and-forget — HA does not know if they succeeded
- A **3-second delay** is required between consecutive commands or the Sikom bridge drops them

**Google Assistant SDK** (`google_assistant_sdk`) is a built-in HA integration (not HACS). It authenticates via OAuth2 against a Google Cloud project. The access token renews automatically every hour via the stored refresh token — no manual key renewal is normally needed. `language_code` is set to `en-US`, so **all commands must be written in English**. If the integration stops working, re-authenticate in HA Settings → Devices & Services → Google Assistant SDK. The refresh token can be invalidated by Google if unused for 6+ months or if access is revoked in the Google account's security settings.

**Available commands:**
```
"set gang to comfort mode"
"set bad to comfort mode"
"set vaskerom to comfort mode"
"set gang to eco mode"
"set bad to eco mode"
"set vaskerom to eco mode"
"set bereder to on"
"set bereder to off"
```

**Modes:**
- `comfort` — active heating to setpoint (used on arrival)
- `eco` — reduced setback temperature (used on departure/vacancy)

**Bereder** (hot water heater) is physically located in the **bod** (storage room). It is turned off by default to save electricity, and controlled by two systems: the arrival/departure scripts, and the bod frost protection (`bod_frostvakt.yaml`). The frostvakt takes priority — it turns bereder on regardless of status when bod temperature drops below threshold, and only turns it off when status is `ledig`.

**Sikom app:** The Sikom app is a separate mobile app that should be checked manually after triggering comfort mode, as there is no HA confirmation that the command was received. Dashboard buttons include a reminder: *"Husk å sjekke Sikom-appen!"*.

**Never call Sikom commands in rapid succession** — always insert a `delay: "00:00:03"` between each command in scripts and automations.

**Every `google_assistant_sdk.send_text_command` must have `continue_on_error: true`.** Without it, a Google failure (e.g. expired OAuth) aborts the whole script — `ankomst_hytta`/`planlegg_ankomst`/`forlat_hytta` would then also skip Daikin, Mill and the status change, and the frostvakt would never send its notification. With it, a Sikom failure only means cold floors, as ADR-0001 assumes. Where a notification matters (frostvakt), send it *before* the Sikom command. Exception: `script.sikom_kommando` (airing) lets the error through, so the comfort scripts keep their flag and `lufting_gjenoppta_varme` retries.

### xComfort Lighting

xComfort is a legacy bus system that communicates **via MQTT** through the local xComfort addon. The `lys_alt_av` script in `scripts.yaml` handles its quirks: it sets brightness to 0 first, then turns off, with retries — direct `turn_off` calls are unreliable. Always use this script (or replicate its pattern) when turning off xComfort lights.

MQTT device triggers for xComfort buttons use `domain: mqtt` with `device_id` — same format as other MQTT buttons.

### Bluetooth LED Strip (TV-lys)

`light.lys_rundt_tv` is a Bluetooth LED strip around the TV in Stue. It uses **optimistic mode** — HA updates its internal state immediately without confirmation from the device. This means scene activation is unreliable: HA compares desired vs. current state, and if they match (due to stale optimistic state), no command is sent to the physical light.

**Workaround:** The automation `lys_rundt_tv_scene_sync` (`automations.yaml`) triggers on state changes of the relevant scene entities and sends explicit `light.turn_on` / `light.turn_off` calls, bypassing the state-comparison logic.

- **On:** `stue_alt_pa`, `stue_dag`, `stue_kveld`, `stue_normal`, `stue_dempet`, `stue_max`, `oppholdsrom.kveld_dempet`, `oppholdsrom.nattlys` — always orange (`rgb_color: [255, 132, 13]`, brightness 222), set in the automation
- **Off:** `stue_alt_av`

Do **not** add `light.lys_rundt_tv` to scenes — it will not work reliably. Control it only via this automation or explicit `light.turn_on/off` calls.

### IKEA Zigbee Bulbs

IKEA Zigbee bulbs (`light.stue_5x_spott` etc.) may turn back on after being switched off if they lose and re-establish Zigbee connectivity, as they restore previous state on reconnect. The alarm automation includes a 2-minute delayed re-off as a workaround.

### Tuya WiFi Bulb (Utelys bad)

`light.utendors_utelys_bad` is a Tuya WiFi bulb controlled via the built-in Tuya integration — **cloud-based**, so it cannot be controlled without internet at the cabin, and it shows `unavailable` when powered off at the wall switch. The integration is set up in the HA UI (`.storage/`, not in git). Area is **Bad**, so it appears in the Bad view via `auto-entities`; it is also included explicitly by `entity_id` in the Utendørs view. Only on/off and brightness are used — color temperature is intentionally left to the Tuya app, so do not send `color_temp` / `color_temp_kelvin` to it.

### Bod Light (door + xComfort button)

Automation `Skru på lys i bod` (`automations.yaml`, `mode: restart`): door contact opens or the bod button sends `on` → light on, then 5 min → blink 3× → 30 s → off. A new trigger restarts the countdown, so pressing the button extends the time (also during blinking). Button `off` → light off and countdown stopped. The button has no HA device trigger; it is read as a raw MQTT event on `xcomfort/12/event` (payload `on`/`off`, xComfort datapoint 12). Other xComfort buttons without HA device triggers can be handled the same way — find the datapoint by listening to `xcomfort/#`.

### Battery Monitoring

Handled by the `sbyx` blueprint (`blueprints/automation/sbyx/low-battery-level-detection-notification-for-all-battery-sensors.yaml`) configured in `automations.yaml`.

**What is monitored:** All HA sensors with `device_class: battery` — includes Zigbee sensors (temperature, door contacts), xComfort wireless buttons, Netatmo rain gauge, and any other battery-reporting device.

**Settings:**
- Threshold: **40%** — intentionally higher than the blueprint default (20%) because some Zigbee sensors become unreliable well above 20% before the reported level catches up
- Frequency: **Mondays at 10:00** (`day: 1`)
- Excluded: all `mobile_app` entities filtered dynamically via `integration_entities('mobile_app')` in the message template — no hardcoded phone entity IDs needed

**Notifications sent:** both `notify.notify` (mobile push) and `persistent_notification.create` (HA bell icon in browser).

**Message format:** `"Sensor name: 36 % (Room)"` — uses `area_name(state.entity_id)` to show which room the device is in. Devices without an assigned area show name and percentage only.

**Note:** The blueprint's `sensors` condition variable is computed independently of our custom message template. If only mobile phones are below threshold, the condition may still pass but the message will be empty (phones are filtered in the template, not in the blueprint's variable).

### Notifications

All notifications use `notify.notify` (broadcasts to all registered mobile apps) rather than device-specific `notify.mobile_app_*` targets. Persistent notifications (`persistent_notification.create`) are added alongside mobile push for anything that should also be visible in the HA browser UI.

### Secrets

`secrets.yaml` is gitignored. See `secrets.example.yaml` for the expected keys (MQTT credentials, Verisure credentials). Never commit the real file.
