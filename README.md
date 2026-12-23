# Plug Buddy

<img src="icon.png" alt="Plug Buddy icon: a gold plug and lightning bolt on black" width="120">

**Your Tesla charging, tracked at home, in your own vault.**

Plug Buddy is a small app that answers the three questions you actually ask
about charging your Tesla, using data logged on a machine in your own house.

**Live demo:** [Plug Buddy demo](https://danieloleary.github.io/plug-buddy/demo/plug-buddy-demo.html).
It runs in your browser on made-up data. No sign-in, nothing real. Yours
runs on yours.

![Plug Buddy, Car tab on a phone](screenshots/demo-car-phone.png)

![Plug Buddy, Car tab on desktop](screenshots/demo-car-desktop.png)

![Plug Buddy, Activity tab on a phone](screenshots/demo-activity-phone.png)

![Plug Buddy, Money tab on a phone](screenshots/demo-money-phone.png)

## What it is

Plug Buddy is a front end over a self-hosted
[TeslaMate](https://docs.teslamate.org/). TeslaMate logs your drives and
charges on a box in your house, under your own Tesla tokens. The Plug Buddy
data store lives on your server, not in a third party's cloud. (One honesty
note: TeslaMate can use external geocoding to resolve addresses. The recipe
covers how to limit that; see SETUP-RECIPE Step 4.)

An [O'Leary Good](https://olearygood.com/) reference project: built for one
family first, then made good enough to hand to anyone.

## What it answers

Three tabs, three jobs:

- **Car.** Can I go? State of charge, range, charge rate in kW and miles per
  hour, ETA to your target, what the session is costing right now, and
  whether you are on the good part of the charge curve for the plug you are
  on. Session graph, charge curve, and an 80 / 90 / 100 target picker.
- **Activity.** One timeline of drives and charges. Nothing else.
- **Money.** What charging costs right now, cost per mile, and one price per
  place: Home, Work, Supercharger.

## What you actually need

Less than it sounds like.

- **Find a box to run it on.** The data has to come from somewhere that is
  always on. That is not a workaround, it is exactly what you are supposed
  to do: your logger on your hardware is the whole point. Any always-on box
  counts: a Raspberry Pi, a NAS, an old laptop, a mini PC, a Mac or PC that
  stays awake, or a small cloud server. It just needs to run Docker. The
  page itself needs no home server: the front end can live entirely on a
  hosted builder, like a ChatGPT site, a Claude artifact, a Lovable
  project, or a Muse Space.
- **Your Tesla tokens, about a minute.** The one pain point is signing in
  to Tesla so TeslaMate can read the car. The route that works: use a Tesla
  token app on your phone or iPad, sign in there, and copy the auth token
  and the refresh token it gives you. You paste them into TeslaMate
  yourself. There is no Tesla developer API key to apply for, and no paid
  third-party logger to buy.
- **An agent, if you want one.** You do not have to run the install
  yourself. This repo is written so an AI assistant can run it end to end:
  tell your agent to set it up, and it does the install, the backups, and
  the checks. You only step in where the owner has to, like pasting tokens.
- **A private way to look at it.** Tailscale or equivalent. Nothing here is
  exposed to the public internet.
- **Not required:** Home Assistant is not required. Homebridge is not
  required. Both are optional extras.

## What you get

The recipe, the guardrails, and the demo front end as a template file. That
demo file is the runnable template: open it in any browser and it runs
as-is. Wiring it to your TeslaMate is a build step you do with your agent,
following SETUP-RECIPE.md. Logging starts when your setup does; TeslaMate
cannot reconstruct drives from before it was running, and gaps in logging
stay gaps, labeled as such.

## Quick start

1. Put TeslaMate on your always-on box with Docker.
2. Sign in with your own Tesla tokens, pasted by you, never shared in chat.
3. Back it up nightly, and prove one restore.
4. Label your places (Home, Work, Supercharger) and price each one with
   your real rate per kWh.
5. Build your front end from the demo in `demo/`, one self-contained HTML
   file. Open it in any browser.

The full recipe, start to finish, is in [SETUP-RECIPE.md](SETUP-RECIPE.md).

## Why not just use TezLab or Tessie?

You can, and many people should. They are good apps and worth their price.
Plug Buddy is not a savings play. It exists for owners who want custody of
their data: their server, their tokens, their house.

## Want a Tesla?

Get a free month of Full Self-Driving (Supervised) when you
[use my link](https://tesla.com/get-app/referral?code=daniel41165).

## Built by O'Leary Good

Plug Buddy is an [O'Leary Good](https://olearygood.com/) reference project:
software built for our own house first, then made good for others.

If you want the same treatment for your own gear, a custom IoT app, a
custom app, or an agent that runs part of your house or your work, get in
touch at [olearygood.com](https://olearygood.com/).

## For agents

Setting this up for your owner? Keep it simple:

1. Read [AGENTS.md](AGENTS.md) first. It carries the guardrails: read-only,
   tokens never in chat, no vehicle commands, verify every number at the
   source. Where anything disagrees with AGENTS.md, AGENTS.md wins.
2. Follow [SETUP-RECIPE.md](SETUP-RECIPE.md) in order. Inventory what your
   owner already has before changing anything, prove one backup restore,
   and gate on readback (the car appears, positions are logging) before
   you call it done.
3. Build the front end from `demo/plug-buddy-demo.html` as the template:
   three tabs, Car, Activity, Money, one snapshot behind every screen.
   Prefer a hosted builder? SETUP-RECIPE.md, "Build the front end your
   way," covers the Claude artifact, ChatGPT, and Lovable routes.

Plug Buddy is not Muse-only: any AI assistant can run it, Muse,
ChatGPT, Codex, Lovable, or another agent, you just tell your agent to
follow this recipe. The data layer is standard parts: TeslaMate's
database, its MQTT feed, and a plain JSON snapshot export, and agents
that speak MCP can reach those same sources through MCP tools, so the
front end and the agent are both swappable. Plug Buddy does not ship its
own MCP server; the sources are standard, which is what makes them easy
to connect.

### Starter prompt

```text
Set up Plug Buddy for me from this repo:
https://github.com/danieloleary/plug-buddy

Read AGENTS.md first and follow its guardrails exactly: read-only, my
tokens never go in chat (I paste them into TeslaMate myself), no vehicle
commands, verify every number at the source before reporting it. Then
follow SETUP-RECIPE.md in order. Inventory what I already have before
changing anything, prove one backup restore, and gate on readback (my car
appears and positions are logging) before you call it done. Build the
front end from the demo as the template: three tabs, Car, Activity, Money.
```

## What is in this repo

- `README.md`: this file.
- `SETUP-RECIPE.md`: the full build recipe, step by step.
- `AGENTS.md`: setup steps and guardrails for agents.
- `demo/plug-buddy-demo.html`: the demo front end, one self-contained
  file, synthetic data only.
- `FIXTURE.md`: the synthetic demo fixture: every demo figure and where
  it comes from.
- `AUDIT.md`: the data-exposure audit run before this repo went public.
- `SECURITY.md`: how the stack stays private, and how to report a problem.
- `CONTRIBUTING.md`: how to help, and what fits the project.
- `HOMEBRIDGE.md`: the Homebridge companion: feasibility, design, estimate.
- `icon.png`: the Plug Buddy mark.
- `screenshots/`: the demo at phone and desktop widths.

## Principles

- Your choice. Run it with any agent you like, on Lovable, Muse,
  ChatGPT, or your own setup, locally or in the cloud. The choice is the
  point.
- Read-only. Plug Buddy reads the car. It never controls it.
- One snapshot, one truth. Every figure on every screen traces to a single
  derivation, with an honest as-of time.
- No placeholder numbers. A tile with no real data does not ship.
- Picture and chart over text. One number per job. No archive slop.
