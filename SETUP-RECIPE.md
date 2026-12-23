# Plug Buddy: build your own Tesla charging app

Plug Buddy: your Tesla charging, tracked at home, in your own vault.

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
2. Put the data directory on durable local storage, not a temp volume.
3. Bind the web ports to localhost and serve them only over the private
   network (for example Tailscale Serve). Verify from the LAN that the ports
   refuse connections; private access is a gate, not a hope.
4. Pick memorable ports if the owner likes that sort of thing. It changes
   nothing functionally.

## Step 2: sign in with owner tokens

1. The OWNER signs in to TeslaMate themselves and pastes their Tesla access
   and refresh tokens directly into TeslaMate on their own machine.
2. Tokens never go in chat. Never in a repo. Never in memory files, logs, or
   screenshots. If a token appears anywhere it should not be, treat it as
   burned and have the owner rotate it.
3. Verify readback: TeslaMate shows the car, its name, and positions logging.
   The stack is read-only. This setup grants no vehicle commands: no locks,
   no climate, no charge start or stop. Keep it that way.

## Step 3: backups before anything clever

1. Nightly database dump to a second disk or volume the owner controls.
2. Prove a restore once, in an isolated throwaway database, before trusting
   the stack: restore the dump, count cars, positions, charging processes,
   and check foreign keys. A backup that has never been restored is a rumor.
3. Keep a week of dailies plus a monthly.

## Step 4: geofences and prices

1. In TeslaMate, label the places the car actually charges: Home, work,
   family, anywhere regular. Place labels only in the app, never exact street
   addresses.
2. Attach the owner's real electricity price to each geofence: their home
   rate per kWh (their off-peak EV rate if they have one), free where family
   lets them plug in free, and a representative Supercharger price per kWh.
3. One price per place. If two screens ever show two prices for the same
   place, that is a bug to fix, not a nuance to explain.

## Step 5: the gadget-tesla pattern

The reading pattern that makes this useful to a Muse:

- Answer from local data first. Current state from TeslaMate (API, MQTT, or
  its database). Drives and charges from the database.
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

Use the Plug Buddy demo Space as the template. Copy its shape, then wire it to
the owner's TeslaMate snapshot.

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
- Refresh on a schedule plus a manual refresh. If refresh fails, show the
  last good snapshot with its age, never a blank or a fake zero.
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
