# Auto-Authorize EV Charger at Home

A Home Assistant automation blueprint for a Zaptec Go charger. It presses the
charger's authorize button automatically when your car is plugged in at home,
and alerts you if the car reports a charging connection fault.

Defaults are set up for a Volvo EX40 (Volvo integration) and a Zaptec Go
(Zaptec integration) with Swedish entity names, but every entity and state
value can be changed.

## How it works

### Auto-authorize

The car's connection status, the car's location and the charger status all
come from cloud services, and they can update in any order. So the blueprint
triggers when **any** of them changes:

- the car's charging connection sensor becomes `connected`,
- the Zaptec charger status becomes `connected_requesting`, or
- the car's location tracker becomes `home`.

It then presses the authorize button only if **all** of these are true:

1. The car is at home (device tracker state is `home`).
2. The car sensor shows `connected`.
3. The charger shows `connected_requesting`.

Whichever update arrives last fires the automation. There's no wait or
timeout, so slow cloud polling on either side doesn't cause a missed
authorization.

Changes coming from `unavailable` or `unknown` are ignored, so a Home
Assistant restart or integration reload won't trigger it.

### Fault alert

If the car's charging connection sensor goes to `fault` and stays there for
the confirmation time (30 seconds by default) while the car is at home, the
blueprint does the following. The same check also runs when the car's
location changes to `home`, so a fault isn't missed if the location update
arrives late.

- sends a high-priority notification to your phone (`ttl: 0`,
  `priority: high`, so Android delivers it right away even in Doze), and
- creates a persistent notification in Home Assistant. It has a fixed ID
  (`ev_charging_fault`), so repeat faults update the same alert instead of
  stacking up.

Both messages include the Zaptec charger status at the time of the fault.

### Charging watchdog

A Zaptec cloud outage or a lost LTE connection on the charger doesn't show up
as a car fault. The car reports `connected` as normal, but the charger never
reaches `connected_requesting` (or the authorize call fails), so charging
silently never starts.

The watchdog catches this. Once the car has been `connected` at home for the
watchdog delay (5 minutes by default), it checks the charger status. If the
charger is still in one of the alert states, it sends the same kind of
high-priority phone notification and creates a persistent notification
(`ev_charging_not_started`).

Default alert states:

| Raw state | Swedish UI label | Meaning here |
|---|---|---|
| `connected_requesting` | Väntar | Car plugged in, never authorized |
| `disconnected` | Frånkopplad | Charger doesn't see the car (often a stale value from a cloud or LTE outage) |
| `unavailable` / `unknown` | Otillgänglig | No contact with the charger |

`connected_charging` (Laddar) and `connected_finished` (Laddning klar) never
trigger an alert.

The phone alert goes through the companion app's push service, not Zaptec, so
it still arrives during a Zaptec or charger LTE outage. It won't arrive if
your home internet connection is down.

**Scheduled or load-balanced charging:** Zaptec also shows
`connected_requesting` (Väntar) when the charger is authorized but waiting for
power. If you deliberately delay charging, remove `connected_requesting` from
the alert states or set a longer delay, otherwise you'll get false alerts.

## Installation

1. Copy `auto_authorize_ev_charger.yaml` to
   `config/blueprints/automation/<your_folder>/` in Home Assistant.
2. Go to **Settings → Developer tools → YAML** and reload automations, or
   restart Home Assistant.
3. Go to **Settings → Automations & scenes → Blueprints**, select
   **Auto-Authorize EV Charger at Home**, and create an automation from it.
4. Fill in the inputs (see below) and save.

## Inputs

| Input | Default | Description |
|---|---|---|
| EV Charging Connection Sensor | `sensor.volvo_ex40_status_for_laddningsanslutning` | Car sensor that reports the charging cable status. |
| EV Connected State Value | `connected` | Raw state when the car is plugged in. |
| EV Fault State Value | `fault` | Raw state when the car reports a connection fault. |
| EV Location Device Tracker | `device_tracker.volvo_ex40_plats` | Car's location tracker. |
| Home Zone State | `home` | Tracker state meaning the car is at home. |
| Zaptec Charger Mode Sensor | `sensor.zap_1_laddstatus` | Zaptec Go status sensor. |
| Charger Connected State Value | `connected_requesting` | Raw charger state when a car is connected and waiting for authorization. |
| Charger Authorize Button | `button.zap_1_auktorisera_laddning` | Zaptec authorize button. |
| Notification Action | *(required)* | Notify action for fault alerts, e.g. `notify.mobile_app_your_phone`. |
| Fault Confirmation Time | 30 seconds | How long the fault state must last before you're alerted. |
| Charging Watchdog Delay | 5 minutes | How long the car must be plugged in at home before the watchdog checks the charger. |
| Charging Watchdog Alert States | `connected_requesting`, `disconnected`, `unavailable`, `unknown` | Charger states that mean charging wasn't authorized. |

State values must match the **raw** states exactly, not the translated text
shown in the UI. Check them under **Developer tools → States**.

For the Volvo connection sensor, the possible states are `connected`,
`disconnected` and `fault`.

## Limitations

- **Car location can be stale.** The Volvo tracker uses the car's last
  reported GPS position. A late update is handled, because the location
  change re-runs the check. But if the car never reports that it's home (for
  example, it went to sleep first), charging isn't authorized.
- **Cloud dependency.** Both integrations and the authorize button rely on
  the Volvo and Zaptec cloud services. If either one is down or slow, the
  authorization can be delayed or missed. The watchdog alerts you when that
  happens, but it can't fix it.
- **No retry.** The button is pressed once. If the cloud call fails, the
  charger stays in `connected_requesting` and the watchdog alerts you.
- **The watchdog depends on the car's cloud too.** It's triggered by the
  car's connection sensor, so if the Volvo cloud is down at the same time,
  you won't get a watchdog alert.
- **Persistent notifications stay** until you dismiss them, even after
  charging starts.
- **Mode `single`.** Triggers that fire while a run is already in progress
  are dropped silently (`max_exceeded: silent`). This is expected, because
  both sides often report the plug-in at almost the same time.

## Updating

If you already have automations created from an older version of this
blueprint, re-import or replace the file, then open each automation and fill
in any new inputs (for example **Notification Action**) before saving.
