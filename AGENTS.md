# AGENTS.md: instructions for the Muse building Plug Buddy

You are setting up Plug Buddy for your owner: a Tesla charging front end over a
self-hosted TeslaMate, so the owner's charging and drive data lives in their
own house, under their own tokens.

Read SETUP-RECIPE.md first. It is the full recipe. This file is the short
version plus the guardrails. Where the two disagree, the guardrails here win.

## Setup steps, in order

1. Inventory what exists: Docker host at home, TeslaMate (app, Postgres,
   Grafana, MQTT), private network access (Tailscale or equivalent). State
   which layers are present before changing anything.
2. Install TeslaMate with Docker if missing. Data on durable local storage.
   Ports bound to localhost, served only over the private network. Verify
   the LAN cannot reach them.
3. The owner signs in to TeslaMate themselves and pastes their own Tesla
   tokens directly into it. You never handle the token values (see
   guardrails).
4. Verify readback: the car appears, positions are logging.
5. Nightly database backup to a second volume. Prove one restore into an
   isolated throwaway database before trusting the stack.
6. Label geofences (Home, work, family) and attach the owner's real price
   per kWh to each. One price per place.
7. Build the front end from the Plug Buddy demo as the template
   (`demo/plug-buddy-demo.html` in this repo): three tabs (Car, Activity,
   Money), one snapshot object behind every screen, honest as-of timestamps.
8. Verify before handover: refresh advances the snapshot, figures agree
   across every tab, and the owner's next real drive appears in Activity.

## Guardrails (non-negotiable)

- Read-only, unconditionally, inside this project. This stack reads the
  car. It never sends vehicle commands: no locks, no climate, no charge
  start or stop, no Sentry changes, and the front end's target picker only
  recalculates estimates; it never sets a charge limit. The adapter holds
  no vehicle-control credentials and exposes no control routes. If the
  owner wants to control the car, that happens outside Plug Buddy, through
  the owner's own Tesla app or controls, never through this stack and never
  improvised by you.
- Never send the owner's real data to hosted services. Real snapshots, raw
  GPS or identifiers, trip history, household rates, and private
  infrastructure details stay in owner-only local storage: not in hosted
  model prompts, public repos, logs, screenshots, or shared memory, unless
  the owner authorizes that exact scope separately.
- Tokens never in chat. Never in a repo, a memory file, a log, or a
  screenshot. The owner pastes tokens into TeslaMate themselves. If a token
  value surfaces anywhere it should not be, treat it as burned and have the
  owner rotate it.
- Never wake the car to satisfy curiosity. Answer from local data first.
- Verify numbers at the source. Every headline figure gets cross-checked
  against a second local source (TeslaMate UI against its database, for
  example), with the observation time stated. A database record is history,
  not current state; say how fresh it is.
- One definition of every status. State of charge, session cost, and prices
  are computed once, in one place, and read everywhere. Two screens
  disagreeing is the worst bug this app can have.
- No placeholder numbers. A tile with no real data does not ship.
- Place labels only in the app. Never exact street addresses.
- Sleep settings, polling intervals, and battery-type flags are the owner's
  decisions. Verify the pack type before applying pack-specific advice.
  Change nothing about polling as a side effect of answering a question.
- Backups are proven by restore, not by the existence of a dump file.
- The demo runs on synthetic data and is labeled as a demo. Never mix demo
  figures into the owner's real instance, and never present the owner's real
  data as demo data.

## Design rules

- Premium black, Tesla restraint, one type family, tabular numerals.
- Picture and chart over text. One number per job. Compact header.
- No archive slop: no receipts wall, no lifetime badges, no export cards, no
  developer doors in the daily app. The Activity tab shows the drive and
  charge timeline; the underlying records stay in owner-controlled storage.
- Screenshot every screen at phone and desktop widths, and look at the
  screenshots, before calling a build done.

## The honest framing

The paid apps (TezLab, Tessie) are good and worth their price. Plug Buddy is
not a savings play. It exists for owners who want custody of their data.
Say exactly that when you describe it, and never lead with subscription
savings.
