# Plug Buddy: build your own Tesla charging app

Your Tesla charging, tracked at home, in your own vault.

A recipe for another Muse to follow end to end, for a Tesla owner who wants a
charging app that answers their questions from data that lives in their own
house.

## Why build this (read this first)

The paid apps are good. TezLab and Tessie are polished, maintained, and worth
what they charge. Nobody should build this to save a subscription.

Build it when the owner wants their charging and drive data living at home:
their own server, their own tokens, no third party holding their trip history.
That is the whole pitch. Data custody, not savings.

What you end up with:

- TeslaMate self-hosted on a machine in the house, logging drives and charges.
- A front end (the Plug Buddy demo is the template) that answers three jobs:
  1. Car: Can I go? What is my state of charge, range, charge rate in kW and
     miles per hour, ETA to my target, what is this session costing right now,
     and am I on the good part of the charge curve for this plug?
  2. Activity: one timeline of drives and charges. Nothing else.
  3. Money: what charging costs right now, and one price per place.

## What you actually need

Short answer: less than it sounds like.

- The page itself needs no home server. The front end can live entirely
  on a hosted builder: a ChatGPT site, a Claude artifact, a Lovable
  project, or a Muse Space.
- The data still has to come from somewhere that is always on, so find a
  box to run it on. That is not a workaround, it is exactly what you are
  supposed to do: your logger on your hardware is the whole point. Any
  always-on box counts: a Raspberry Pi, a NAS, an old laptop, a mini PC,
  a Mac or PC that stays awake, or a small cloud server. TeslaMate needs
  that one box to run Docker, and it is the only real requirement. The
  upstream project you are installing is TeslaMate itself:
  https://github.com/teslamate-org/teslamate
- You do not have to run the install yourself. This recipe is written so
  an agent can run it end to end: tell your agent to set it up, one
  command, and the agent does the install, the backups, and the checks.
  You only step in where the recipe says the owner acts, like pasting
  tokens.
- Home Assistant is not required. Homebridge is not required. Both are
  optional extras, and HOMEBRIDGE.md describes an optional add-on only.
- The one pain point is signing in to Tesla so TeslaMate can read the
  car. The route that works: use a Tesla token app on your phone or iPad,
  sign in there, and copy the auth token and the refresh token it gives
  you. It takes about a minute. You paste those tokens into TeslaMate,
  following Step 2. There is no Tesla developer API key to apply for on
  the standard path, and no paid third-party logger to buy.
- Read-only throughout, and your tokens stay with you.

## Step 0: what you need

- A Tesla the owner controls, and the owner's Tesla account.
- An always-on machine at home (a Mac mini, a Raspberry Pi, a small server).
  Docker on it.
- A private way to reach the stack (Tailscale or equivalent). TeslaMate and
  its database are never exposed to the public internet.
- Disk you control for the database and nightly backups.

## Step 1: self-host TeslaMate

1. Install TeslaMate with Docker Compose from the official TeslaMate project:
   the app, its Postgres database, Grafana, and an MQTT broker.
   Guide: https://docs.teslamate.org/docs/installation/docker/
2. Put the data directory on durable local storage, not a temp volume.
3. Order matters here: the upstream Docker example starts with
   network-facing web services and limited built-in authentication. Before
   the first real sign-in, bind the web ports to localhost and serve them
   only over the private network (for example Tailscale Serve), and set
   owner-generated secrets for the database, Grafana, and the broker.
   Verify from the LAN that the ports refuse connections, and verify from
   the owner's viewing device that the private route works. Private access
   is a gate, not a hope. Use the default ports from the example unless a
   conflict forces a change; if you change one, change it in the serving
   configuration and the URL at the same time.

## Step 2: sign in with owner tokens

How tokens are generated is covered by TeslaMate's own guide:
https://docs.teslamate.org/docs/installation/tokens/

1. The OWNER gets their tokens the easy way: open a Tesla token app on
   their phone or iPad, sign in to Tesla there, and copy the auth token
   and the refresh token it shows. About a minute, start to finish. Then
   the owner pastes those tokens directly into TeslaMate on their own
   machine.
2. Tokens never go in chat. Never in a repo. Never in memory files, logs, or
   screenshots. If a token appears anywhere it should not be, treat it as
   burned and have the owner rotate it.
3. Verify readback: TeslaMate shows the car, its name, and positions logging.
   The stack is read-only. This setup grants no vehicle commands: no locks,
   no climate, no charge start or stop. Keep it that way.

## Step 3: backups before anything clever

Backup and restore procedures:
https://docs.teslamate.org/docs/maintenance/backup/ and
https://docs.teslamate.org/docs/maintenance/restore/

1. Nightly database dump to a second disk or volume the owner controls, on
   an independent device where possible, with restrictive permissions.
2. The recovery set is more than the dump: it includes the TeslaMate
   configuration and its token encryption key, the geofence prices, and the
   front-end version, stored owner-only. Lose the encryption key and the
   stored tokens are unrecoverable; the owner signs in again from scratch.
3. Prove a restore once, in an isolated throwaway database, before trusting
   the stack: restore the dump, count cars, positions, charging processes,
   and check foreign keys. A backup that has never been restored is a rumor.
4. Keep a week of dailies plus a monthly.

## Step 4: geofences and prices

1. In TeslaMate, label the places the car actually charges: Home, work,
   family, anywhere regular. Place labels only in the app, never exact street
   addresses.
2. Attach the owner's real electricity price to each geofence: their home
   rate per kWh (their off-peak EV rate if they have one), free where family
   lets them plug in free, and a representative Supercharger price per kWh.
   A price is an owner-selected effective rate: record its currency, the
   date it took effect, and what it is based on. A representative price is
   an estimate; the app labels it as one. Free and unknown are different
   states and display differently.
3. One price per place. If two screens ever show two prices for the same
   place, that is a bug to fix, not a nuance to explain.
4. Geocoding honesty: TeslaMate can resolve drive and charge addresses
   through external geocoding services, and its web UI can search addresses
   in the browser. An owner who wants the strict version of data custody
   should review those settings and limit or disable lookups they do not
   want leaving the house: https://docs.teslamate.org/docs/faq/

## Step 5: the gadget-tesla pattern (optional, for assistant users)

The reading pattern that makes this useful to a Muse. Skip this step if
the owner has no assistant; the app does not depend on it.

- Answer from local data first. Live state comes over TeslaMate's MQTT
  integration, its supported integration surface:
  https://docs.teslamate.org/docs/integrations/mqtt/
  Drives and charges come from the database through a read-only,
  version-pinned adapter: TeslaMate's internal schema is not a stable
  public contract, so pin the TeslaMate version you tested against, and
  make the adapter fail visibly, never silently, when the schema changes.
- Never wake the car to satisfy curiosity.
- Cross-check any headline number against a second local source and state
  the observation time. The layers update on different cadences and will
  disagree slightly; that is normal.
- Read-only by default. Vehicle commands only on the owner's explicit word,
  through a command path the owner already controls, never improvised.
- Sleep settings, polling intervals, and battery-type flags are the owner's
  decisions. Verify the pack type before applying pack-specific advice.

If your Muse ecosystem has a gadget or skill system, write this pattern down
as a small local skill with the owner's stack details (ports, car id,
geofence prices, query path) in a local appendix. Secrets stay metadata-only
in a registry: where they live, never what they are.

## Step 6: build the front end from the demo

Use the Plug Buddy demo as the template: `demo/plug-buddy-demo.html` in this
repo, one self-contained file running on synthetic data. Open it in a
browser to see the exact shape. Copy its shape, then wire it to the owner's
TeslaMate snapshot.

Structure:

- Three tabs: Car, Activity, Money. That is all.
- Car tab: hero (state of charge huge, range in miles, car on black), then
  the charge console: kW into the battery, miles per hour, ETA to the charge
  limit, cost of the session right now, and an optimal-for-this-plug verdict
  (a trickle plug and a Supercharger have different "good"; judge against
  the plug, not against the fastest charger on earth). Session graph,
  charge curve against a reference fast-charge curve, and a target picker
  (80 / 90 / 100) that computes time, clock time, kWh, range, and cost from
  the same live rate. A short timeline under it: next trip if known, current
  charge, last charge, last drive.
- Activity tab: the full timeline of drives and charges, miles and kWh.
  No totals invented above the history.
- Money tab: cost right now first, then one price per place, then cost per
  mile. Savings comparisons, if the owner wants one, live here and only
  here, labeled with the baseline they chose.

Data contract:

- One snapshot object, derived once, read by every tab. Every figure on
  every screen traces to it. Two screens disagreeing is the worst bug this
  app can have.
- Every screen carries an honest as-of timestamp. Stale data says so, in
  words, and never dresses up as live.
- Refresh on a schedule plus a manual refresh. A sane default: refresh when
  the app opens, then hourly, reading only local sources. Manual refresh
  never changes the car's polling settings. The as-of time is the source's
  observation time, not the time the page rendered. If refresh fails, show
  the last good snapshot with its age, never a blank or a fake zero. Before
  the first good snapshot exists, the app says so plainly: no data yet.
- The target picker is an estimate calculator, nothing more. Changing the
  target recalculates time and cost on screen. It never changes the car's
  charge limit or any vehicle setting.
- No placeholder numbers. A tile with no real data does not ship; it waits
  until the data exists.

Design rules (these are the product):

- Premium black, Tesla restraint. One type family (Manrope is a good
  self-hosted stand-in), geometric tabular numerals.
- Picture and chart over text. If a paragraph is explaining what a chart
  could show, delete the paragraph and draw the chart.
- One number per job. Every figure earns its place by answering a question
  the owner actually asks.
- No archive slop. Old receipts, lifetime badges, export cards, and
  developer doors do not belong in the app. History the owner wants to keep
  lives in project files, not in the daily driver screen.
- Compact header, big tap targets. Screenshot every screen at phone and
  desktop widths and actually look at them before calling it done.

## Build the front end your way

Step 6 builds the front end as one self-contained HTML file, the route
with the fewest moving parts. If the owner would rather build the screens
in a hosted AI builder they already use, that works too. The shape is the
same everywhere: three tabs, three jobs, one snapshot behind every
screen. Only the workbench changes. None of these routes is Muse-only:
any AI assistant can run the recipe and build these screens, and the
snapshot behind them comes from standard sources, TeslaMate's database,
its MQTT feed, or a plain JSON export, that agents speaking MCP can
reach through MCP tools. Plug Buddy does not ship its own MCP server;
the sources are standard, which is what makes them easy to connect.

Every route below starts from the same starter prompt, adapted from the
README:

```text
Build me a Tesla charging front end called Plug Buddy: three tabs, Car,
Activity, Money. Car answers: can I go, state of charge, range, charge
rate in kW and miles per hour, ETA to my target, what this session costs
right now, and whether I am on the good part of the charge curve for this
plug. Activity is one timeline of drives and charges. Money is cost
right now and one price per place: Home, Work, Supercharger. Premium
black, picture and chart over text, one number per job, compact header.
I will paste a snapshot of my charging data below. Build only from those
numbers, invent nothing, and label the page Demo if the data is
synthetic.
```

And every route is fed the same thing: one snapshot of the owner's
TeslaMate data, in this shape:

- Car right now: state of charge, range in miles, charging or not, charge
  rate in kW and miles per hour if charging, charge limit, current place.
- This session: start time, kWh so far, and cost so far at that place's
  price.
- Places and prices: Home, Work, Supercharger, one price per kWh each.
  Use the owner's real figures, free included where a place is free.
- Recent history: the last drives and charges, each with its place, miles
  or kWh, and when.

Two honest limits apply to all three routes:

- The front end is the easy part. The data source is TeslaMate running at
  home, and that part never moves into a hosted builder. Tokens stay with
  the owner, inside TeslaMate, and never get pasted into a builder.
- Anything pasted into a hosted builder leaves the house. Build the shape
  on the synthetic demo numbers if custody matters most, and feed real
  numbers only with the owner's eyes open. Read-only always: no route
  here adds vehicle commands.

### Claude artifact (claude.ai)

1. Export a snapshot from TeslaMate in the shape above. Start with the
   synthetic demo figures if the owner wants to see it work before any
   real numbers move.
2. Open claude.ai, start a new chat, and paste the starter prompt with
   the snapshot under it. Ask Claude to build it as an artifact.
3. Check the artifact against the snapshot figure by figure: state of
   charge, session cost, one price per place. Fix disagreements in the
   chat until every screen reads from the same snapshot.
4. Label it Demo while the data is synthetic. If real figures go in, the
   as-of time on screen is the snapshot's time, stated in words.
5. Refresh by hand. An artifact is a static page: it cannot reach back
   into the house for new data. Updating it means exporting a fresh
   snapshot and pasting it in again. An owner who wants the page live
   should use the Step 6 file wired to their own stack instead.

### ChatGPT site or app

1. Export the same snapshot, in the same shape.
2. Open ChatGPT, paste the starter prompt with the snapshot under it, and
   ask it to build the front end as a site or app: one page, three tabs,
   the design rules from Step 6.
3. Work through it in the chat until every figure matches the snapshot,
   then download the finished file.
4. Keep the file where the owner controls it: on the home machine,
   reached over the private network. A public link with real numbers in
   it gives the custody away.
5. The static caveat, in plain words: the numbers in that file are the
   numbers from the day it was built. Refreshing means a new export and a
   rebuild, or editing the snapshot inside the file by hand.

### Lovable

1. Create a new Lovable project and paste the starter prompt. Attach the
   screenshots from this repo so it builds to the same shape.
2. Hold it to the design rules: premium black, picture and chart over
   text, one number per job, three tabs only, compact header.
3. Connect it to the owner's own data export: export the TeslaMate
   snapshot in the shape above from the home stack and feed that export
   to the project as its data source. Refresh the export on a schedule.
   The app reads the export, never the car.
4. If the numbers in it are synthetic, label it Demo on screen. A Lovable
   project is hosted, so real trip history placed in it has left the
   house. Most owners will keep the Lovable version as the demo and run
   the real one at home.

## Step 7: verify before you hand it over

- Refresh proof: trigger a refresh and watch the snapshot timestamp advance.
- Restore proof: see Step 3. Do it before the owner relies on history.
- Cross-screen check: state of charge, range, and session kWh identical on
  every tab and on any widget.
- Drive proof: after the owner's next real drive, confirm the trip appears
  in TeslaMate and in Activity. Until then, say the drive story is unproven.

## What this is not

- Not a replacement pitch against TezLab or Tessie. Owners who are happy
  there should stay.
- Not a control app. It reads. It does not drive the car.
- Not a cloud service. If the data leaves the house, the point is gone.
