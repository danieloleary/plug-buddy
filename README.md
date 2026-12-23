# Plug Buddy

![Plug Buddy icon](icon.png)

Your Tesla charging, tracked at home, in your own vault.

Plug Buddy is a charging app for one Tesla and one household. It is a front
end over a self-hosted [TeslaMate](https://docs.teslamate.org/), so every
drive and every charge is logged on a machine in your own house, under your
own Tesla tokens. No third party holds your trip history.

An [O'Leary Good](https://olearygood.com/) reference project: built for one
family first, then made good enough to hand to anyone.

## What it answers

Three tabs, three jobs:

- **Car.** Can I go? State of charge, range, charge rate in kW and miles per
  hour, ETA to your target, what the session is costing right now, and
  whether you are on the good part of the charge curve for the plug you are
  on. Session graph, charge curve, and an 80 / 90 / 100 target picker.
- **Activity.** One timeline of drives and charges. Nothing else.
- **Money.** What charging costs right now, and one price per place: Home,
  Family, Supercharger.

## Screenshots

The demo runs on synthetic data. Yours runs on yours.

![Plug Buddy demo, Car tab on a phone](screenshots/demo-car-phone.png)

![Plug Buddy demo, Car tab on desktop](screenshots/demo-car-desktop.png)

![Plug Buddy demo, Activity tab on a phone](screenshots/demo-activity-phone.png)

![Plug Buddy demo, Money tab on a phone](screenshots/demo-money-phone.png)

## Quick start

1. Self-host TeslaMate with Docker on an always-on machine at home.
2. Sign in with your own Tesla tokens, pasted by you, never shared in chat.
3. Back it up nightly, and prove one restore.
4. Label your geofences and price each one with your real rate per kWh.
5. Build the front end from the demo Space as the template.

The full end-to-end recipe is in [SETUP-RECIPE.md](SETUP-RECIPE.md).
If you are a Muse setting this up for your owner, read
[AGENTS.md](AGENTS.md) first: it carries the guardrails (read-only, tokens
never in chat, no vehicle commands, verify every number at the source).

## Why not just use TezLab or Tessie?

You can, and many people should. They are good apps and worth their price.
Plug Buddy is not a savings play. It exists for owners who want custody of
their data: their server, their tokens, their house.

## What is in this package

- `README.md` — this file.
- `SETUP-RECIPE.md` — the full build recipe, step by step.
- `AGENTS.md` — setup steps and guardrails for the receiving Muse.
- `AUDIT.md` — the data-exposure audit run before this repo went public.
- `HOMEBRIDGE.md` — the Homebridge companion: feasibility, design, estimate.
- `icon.png` — the Plug Buddy mark.
- `screenshots/` — the demo at phone and desktop widths.

## Principles

- Read-only. Plug Buddy reads the car. It never controls it.
- One snapshot, one truth. Every figure on every screen traces to a single
  derivation, with an honest as-of time.
- No placeholder numbers. A tile with no real data does not ship.
- Picture and chart over text. One number per job. No archive slop.
