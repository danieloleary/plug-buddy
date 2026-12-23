# Plug Buddy for Homebridge: feasibility and design

Researched Dec 23, 2026. Verdict first, then the evidence and the design.
Nothing here is built yet; this is the plan Dan approves before any code.

## Verdict

Feasible, small, and a genuine gap. No maintained Homebridge plugin reads a
local TeslaMate today. Every existing Tesla plugin for Homebridge talks to a
cloud (Tesla's owner API, TeslaFi, or Teslemetry), most of them exist to
control the car, and the two polished ones need a paid third-party account.
A read-only plugin that subscribes to TeslaMate's local MQTT topics is a
weekend-class build in the Harvest pattern, and it is the only design that
keeps Plug Buddy's promise: the data never leaves the house.

## What already exists

- **homebridge-tesla** (nfarina): the original. Talks to Tesla's owner API
  with the owner's refresh token, exposes locks, climate and charge
  switches, and charge level. Control-first, cloud-dependent, and last
  published about three years ago, before Tesla retired the owner API
  endpoints it was built on.
  Source: https://npm.io/package/homebridge-tesla
- **homebridge-teslafi** (loftux): reads the TeslaFi API instead of Tesla
  directly, which protects the car's sleep. Still a paid cloud in the middle,
  and still control-oriented: Sentry, charge start/stop, charge port, wake.
  Source: https://github.com/loftux/homebridge-teslafi
- **homebridge-teslemetry**: the modern, maintained one. Real-time Fleet
  Telemetry streaming, battery service included, 1.0 release. Requires a
  paid Teslemetry subscription and a virtual key, because it also sends
  commands. Excellent plugin, wrong trade for Plug Buddy: the data custody
  is the product.
  Source: https://teslemetry.com/docs/homebridge/introduction
- **homebridge-tesla-wall-connector**: proof the read-only local pattern
  works and ships. Reads a Wall Connector's local API, reports only, even
  offers a Matter mode for Apple Home's Energy view. Different device (the
  charger, not the car), same philosophy.
  Source: https://socket.dev/npm/package/homebridge-tesla-wall-connector
- **The hand-rolled route**: TeslaMate already publishes everything to MQTT,
  and Home Assistant users wire those topics into sensors routinely. In
  Homebridge-land the equivalent is a generic MQTT accessory plugin plus
  hand-written config per topic. It works, but it is exactly the friction a
  named plugin removes.
  TeslaMate MQTT docs: https://docs.teslamate.org/docs/integrations/mqtt/

## What TeslaMate already publishes

Under `teslamate/cars/<car_id>/`, retained, no polling of the car by the
plugin at all:

- `battery_level` and `usable_battery_level` (percent)
- `charging_state` (Charging, Disconnected, Stopped, NoPower, Complete)
- `plugged_in` (true/false)
- `state` (online, asleep, charging, driving, updating)
- `charger_power`, `charger_voltage`, `charger_actual_current`
- `charge_energy_added`, `time_to_full_charge`, `charge_limit_soc`
- `est_battery_range_km` / rated range, `odometer`, `locked`, geofence name

## What HomeKit can honestly show for a car, read-only

HomeKit has no car accessory type, so a plugin composes standard services:

- **Battery service**: BatteryLevel, ChargingState (not charging / charging /
  charged), StatusLowBattery with a configurable threshold. This is the
  headline tile: percent plus charging at a glance, and Siri can answer
  "what is the car's battery."
- **Contact sensor "Plugged in"**: closed when plugged_in is true. Drives
  automations like "notify me at 21:00 if the car is home and unplugged."
- **Occupancy sensor "Car home"**: occupied when the geofence topic reads
  Home (falling back to state plus plugged_in if a setup has no geofence).
  Presence without tracking: the plugin never exposes latitude or longitude
  to HomeKit.
- **Humidity-sensor-style readouts are a hack; skip them.** Charger power
  and range do not map cleanly onto a stock service. They stay in the Plug
  Buddy app, where they belong. (The Eve app's custom energy
  characteristics are an option later, not v1.)

What Dan should NOT get, by design:

- No lock service, no climate switch, no charge start/stop switch, no
  Sentry switch, no wake button. The moment the plugin can send a command
  it needs Tesla credentials and a command path, and Plug Buddy's read-only
  promise is gone. Existing plugins already serve people who want control.

## The Plug Buddy Homebridge companion, designed

- **Name**: homebridge-plug-buddy (npm), platform `PlugBuddy`.
- **Shape**: dynamic platform plugin, TypeScript, Homebridge 1.8+ and 2.x,
  child bridge recommended, config schema in the Harvest style (settings
  UI in Homebridge Config UI X, sensible defaults, nothing required beyond
  the broker).
- **Config**: broker URL (default mqtt://localhost:1883), optional broker
  username/password (stored in Homebridge config, never logged), car id
  (default 1), optional MQTT namespace, low battery threshold (default
  20 percent), home geofence name (default "Home").
- **Behavior**: subscribes once to `teslamate/cars/<id>/#`, keeps the last
  retained value per topic, updates the three services above on change.
  Read failures show as "No Response" only when the broker itself is down;
  a sleeping car is normal and keeps its last values, because TeslaMate
  retains them. The plugin never publishes to the broker and never touches
  the car.
- **Privacy**: no location topics subscribed at all. The subscription list
  is an allowlist: battery, charging, plugged, state, geofence. That is a
  feature worth printing in the README.
- **Verification before publish** (Harvest gates): live readback against a
  real TeslaMate (values in Apple Home match TeslaMate's own UI), broker
  kill test (accessory goes stale honestly, recovers on reconnect), sleep
  test (car sleeps undisturbed overnight), config UI screenshot pass.

## Honest build estimate

- Core plugin (MQTT subscribe, three services, config schema): one focused
  build session, roughly 300 to 400 lines of TypeScript. The pattern is
  Harvest with a different data source.
- Hardening, README, icon, npm and Homebridge verification steps: one more
  session. Homebridge's verified-plugin review is the long pole and runs on
  their clock, not ours; budget calendar weeks for the badge, days for the
  code.
- Maintenance: low. TeslaMate's MQTT topics are a documented, stable
  surface; the risk is Homebridge platform churn, which Dan already rides
  with Harvest.

## Sources

- TeslaMate MQTT integration: https://docs.teslamate.org/docs/integrations/mqtt/
- homebridge-tesla: https://npm.io/package/homebridge-tesla
- homebridge-teslafi: https://github.com/loftux/homebridge-teslafi
- homebridge-teslemetry: https://teslemetry.com/docs/homebridge/introduction
- homebridge-tesla-wall-connector analysis: https://socket.dev/npm/package/homebridge-tesla-wall-connector
