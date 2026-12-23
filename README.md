# Plug Buddy

<img src="icon.png" alt="Plug Buddy icon: a gold plug and lightning bolt on black" width="120">

Your Tesla charging, tracked at home, in your own vault.

Plug Buddy is a charging app for one Tesla and one household. It is a front
end over a self-hosted [TeslaMate](https://docs.teslamate.org/), so drives
and charges are logged on a machine in your own house, under your own Tesla
tokens. The Plug Buddy data store lives on your server, not in a third
party's cloud. (One honesty note: TeslaMate can use external geocoding to
resolve addresses. The recipe covers how to limit that; see SETUP-RECIPE
Step 4.)

An [O'Leary Good](https://olearygood.com/) reference project: built for one
family first, then made good enough to hand to anyone.

**Live demo:** [Plug Buddy demo](https://danieloleary.github.io/plug-buddy/demo/plug-buddy-demo.html),
the demo front end running in your browser on synthetic data. No sign-in,
nothing real.

## Who this is for, and what you need

For a Tesla owner who is comfortable running a small server at home, or who
has a Muse (an AI setup assistant) to run it for them. You need:

- An always-on machine at home with Docker (a Mac mini, a Raspberry Pi, a
  small server).
- Your own TeslaMate login, created by you in your own TeslaMate. Your
  assistant never sees your tokens.
- A private way to view the app (Tailscale or equivalent). Nothing here is
  exposed to the public internet.

What you get today: the recipe, the guardrails, and the demo front end as a
template file. That demo file is the runnable template: open it in any
browser and it runs as-is. Wiring it to your TeslaMate is a build step your
Muse does with you, following SETUP-RECIPE.md. Logging starts when your
setup does; TeslaMate cannot reconstruct drives from before it was running,
and gaps in logging stay gaps, labeled as such.

## What it answers

Three tabs, three jobs:

- **Car.** Can I go? State of charge, range, charge rate in kW and miles per
  hour, ETA to your target, what the session is costing right now, and
  whether you are on the good part of the charge curve for the plug you are
  on. Session graph, charge curve, and an 80 / 90 / 100 target picker.
- **Activity.** One timeline of drives and charges. Nothing else.
- **Money.** What charging costs right now, cost per mile, and one price per
  place: Home, Work, Supercharger.

## Screenshots

The demo runs on synthetic data. Yours runs on yours.

![Plug Buddy demo, Car tab on a phone](screenshots/demo-car-phone.png)

## Quick start

1. Self-host TeslaMate with Docker on an always-on machine at home.
2. Sign in with your own Tesla tokens, pasted by you, never shared in chat.
3. Back it up nightly, and prove one restore.
4. Label your geofences and price each one with your real rate per kWh.
5. Build the front end from the demo in `demo/` as the template: one
   self-contained HTML file, synthetic data, open it in any browser.

The full end-to-end recipe is in [SETUP-RECIPE.md](SETUP-RECIPE.md).
If you are a Muse setting this up for your owner, read
[AGENTS.md](AGENTS.md) first: it carries the guardrails (read-only, tokens
never in chat, no vehicle commands, verify every number at the source).

More of the demo:

![Plug Buddy demo, Car tab on desktop](screenshots/demo-car-desktop.png)

![Plug Buddy demo, Activity tab on a phone](screenshots/demo-activity-phone.png)

![Plug Buddy demo, Money tab on a phone](screenshots/demo-money-phone.png)

## Run it with your agent

The fastest way to run Plug Buddy is to hand this repo to your own AI agent
and let it follow the recipe. Every path below ends at the same place:
[AGENTS.md](AGENTS.md) for the guardrails, [SETUP-RECIPE.md](SETUP-RECIPE.md)
for the steps, in that order.

Plug Buddy is not Muse-only: any AI assistant can run it, Muse,
ChatGPT, Codex, Lovable, or another agent, you just tell your agent to
follow this recipe. The data layer is standard parts: TeslaMate's
database, its MQTT feed, and a plain JSON snapshot export, and agents
that speak MCP can reach those same sources through MCP tools, so the
front end and the agent are both swappable. Plug Buddy does not ship its
own MCP server; the sources are standard, which is what makes them easy
to connect.

**Muse.** Give your Muse the repo link and the starter prompt below.
Muse reads AGENTS.md, inventories your setup, walks the recipe in order,
and gates on readback before calling anything done. You paste your own
Tesla tokens into TeslaMate when it asks. Nothing else needs you.

**Codex.** Point Codex at the repo and give it the whole job in one prompt,
not step by step: read AGENTS.md and SETUP-RECIPE.md, set up the stack, and
write a report file as it goes. Then have it verify its own report against
the running stack (car present, positions logging, one restore proven)
before you trust it.

**Claude (claude.ai or Claude Code).** Claude can read this repo and do the
same flow: AGENTS.md first, recipe second, guardrails always. In Claude
Code, clone the repo and paste the starter prompt. In claude.ai, paste the
repo link and the starter prompt, and have Claude walk you through the
parts it cannot run itself.

**Lovable.** Lovable is the fast path for the front end only. Give it the
screenshots in this repo and the design rules from AGENTS.md (premium black,
picture and chart over text, one number per job, three tabs: Car, Activity,
Money) and let it rebuild the screens. The data layer still comes from your
own TeslaMate, set up with the recipe.

**No agent, by hand.** You can do this yourself in an afternoon: install
TeslaMate with Docker on an always-on machine at home, sign in with your
own tokens, prove one backup restore, label your geofences with your real
price per kWh, then build the three screens from the demo. SETUP-RECIPE.md
is written to be followed by a person, not just an agent.

**Prefer a hosted builder for the front end?** [SETUP-RECIPE.md](SETUP-RECIPE.md),
"Build the front end your way," covers the Claude artifact, ChatGPT, and
Lovable routes step by step.

**No home server?** [SETUP-RECIPE.md](SETUP-RECIPE.md), "What you actually
need," has the short version: the page can live on a hosted builder, and
TeslaMate just needs one always-on box. No Home Assistant, no Homebridge.

### Starter prompt

Paste this into any of the agents above:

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

## Why not just use TezLab or Tessie?

You can, and many people should. They are good apps and worth their price.
Plug Buddy is not a savings play. It exists for owners who want custody of
their data: their server, their tokens, their house.

## What is in this package

- `README.md`: this file.
- `SETUP-RECIPE.md`: the full build recipe, step by step.
- `AGENTS.md`: setup steps and guardrails for the receiving Muse.
- `demo/plug-buddy-demo.html`: the demo front end, one self-contained
  file, synthetic data only.
- `FIXTURE.md`: the synthetic demo fixture: every demo figure and where
  it comes from.
- `AUDIT.md`: the data-exposure audit run before this repo went public.
- `HOMEBRIDGE.md`: the Homebridge companion: feasibility, design, estimate.
- `icon.png`: the Plug Buddy mark.
- `screenshots/`: the demo at phone and desktop widths.

## Principles

- Read-only. Plug Buddy reads the car. It never controls it.
- One snapshot, one truth. Every figure on every screen traces to a single
  derivation, with an honest as-of time.
- No placeholder numbers. A tile with no real data does not ship.
- Picture and chart over text. One number per job. No archive slop.

## Want a Tesla?

Get a free month of Full Self-Driving (Supervised) when you
[use my link](https://tesla.com/get-app/referral?code=daniel41165).

## Built by O'Leary Good

Plug Buddy is an [O'Leary Good](https://olearygood.com/) reference project:
software built for our own house first, then made good for others.

If you want the same treatment for your own gear, a custom IoT app, a
custom app, or an agent that runs part of your house or your work, get in
touch at [olearygood.com](https://olearygood.com/).
