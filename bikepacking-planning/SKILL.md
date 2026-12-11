---
name: bikepacking-route-planner
description: >-
  Plan multi-day European river/rail bikepacking routes for a fixed group of
  6 fit road cyclists riding loaded panniers. USE FOR: proposing or vetting a
  cycle tour, building a day-by-day stage plan with stage and total distances,
  producing an elevation profile for the whole route and for each stage,
  generating and verifying downloadable GPX tracks for the whole route and
  each stage,
  checking that stages end near bookable accommodation, validating that the
  start and finish are reachable by train, estimating realistic daily
  distances, suggesting sightseeing and natural/historical points of interest
  along the way, comparing candidate routes (e.g. Main-Radweg vs Drauradweg),
  self-verifying the plan with an LLM-as-judge pass, or sanity-checking route
  length and elevation claims. DO NOT USE FOR: single-day rides, mountain-bike
  / gravel technical routing, or trips where lodging is camping/self-supported.
---

# Bikepacking Route Planner

A skill for planning scenic, low-traffic, multi-day European cycle tours for a
specific group. It encodes the group's hard constraints so every proposed route
is realistic and immediately actionable.

## The group (default profile — ALWAYS confirm via intake)

These are **defaults, not fixed facts.** At the start of every plan you **must
ask** the group-profile intake questions (see "Intake questions") and override
any of the values below with the user's answers. Never silently assume the
defaults — confirm party size, who is riding (adults / children), and the
maximum expected daily distance on flat terrain before sizing any stage.

- **Party size:** default 6 cyclists riding together as one group — **confirm the
  actual number** (it changes lodging room counts and train bike-reservation needs).
- **Riders:** default all adults — **ask whether any are children**, because kids
  cut the realistic daily distance, change the pace, and may need different lodging.
- **Bikes:** loaded with panniers / bikepacking bags (touring weight, not racing light).
- **Fitness:** strong, experienced road cyclists.
- **Comfortable daily distance:** default **100–120 km/day on flat terrain** —
  **ask for the group's own maximum expected flat-day distance** and use that
  answer to set the soft cap below (don't assume 111 km if they say otherwise).
  - Treat 100–120 km as the *flat* comfort range, not the maximum.
  - **Target each stage at a soft cap of ~111 km/day** *(or the group's confirmed
    maximum flat-day distance from intake, whichever they gave)*. Aim every riding
    day at **roughly that cap or less**; this is the planning target the stages
    should be balanced around, not the 120 km ceiling. If intake reveals children
    or a lower stated maximum, **lower the cap accordingly** for every stage.
  - **"Approximately" because stages must end where you can sleep.** The cap is a
    target, not a hard wall: an overnight has to land on a town with bookable
    lodging, so a stage may run a little over (or under) ~111 km when the nearest
    viable town sits further along. Where the lodging towns are genuinely spaced
    **wider than ~111 km apart** (e.g. the Drava's Lienz / Villach / Lavamünd at
    ~117 km spacing), either add a riding day to get back under the target, or keep
    the longer stage and **flag it explicitly as a documented geographic exception**
    (overnight towns too far apart to split) — never silently exceed it.
  - Reduce the daily target when a stage has meaningful climbing, rough
    surface, headwind exposure, or many sightseeing stops.
- **Lodging:** indoor only — guesthouses / pensions / private rooms booked via
  Airbnb / Booking.com. **No camping, no self-support.**
- **Home base / travel:** the group travels by train. **Prague is the default**
  departure and return city, but always confirm the actual departure station and
  the required return station (see "Intake questions") — they may differ, and the
  total travel-day length depends on them.

## Prior routes already done (don't re-propose; use as the taste benchmark)

- Donauradweg — Passau → Bratislava
- Elberadweg — Magdeburg → Prague
- Innradweg — St. Moritz → Passau

These define the desired character: well-signed **river cycle paths**, mostly
flat, dense accommodation, scenic but **not overcrowded**.

## Hard constraints (a route MUST satisfy all of these)

1. **Rail-reachable start.** The route's starting town must be reachable by
   train from the **departure city** (default Prague) without an excessively
   long journey. Prefer comfortable same-day connections over multi-leg,
   all-day transfers.
2. **Rail-reachable finish.** The end town must have a train connection that
   gets the group (and bikes) back to the **return city** (default Prague).
3. **Bike capacity on trains.** Verify the relevant operators (ČD / DB / ÖBB /
   SŽ etc.) allow bikes on the chosen connections, and that there is capacity
   for the **confirmed number of bikes**. Bike spaces are limited (often only 5–8 per train) and
   usually require **reservation** — flag this explicitly and recommend booking
   as soon as reservations open (often ~6 months ahead).
4. **Stages end where you can sleep.** Every stage must finish in (or within a
   short, easy ride of) a town/village that plausibly has bookable indoor
   lodging for the confirmed party size. Never end a stage in the middle of nowhere.
5. **Refreshment stops mid-stage.** Each stage should pass through towns or
   villages spaced so the group can stop for food/coffee/water roughly every
   25–40 km. Avoid long empty stretches with no services.
6. **Scenic and low-traffic.** Favour dedicated, signed cycle paths along
   rivers/lakes/valleys over road routes. Avoid busy roads and overcrowded
   tourist corridors where possible.

## Soft preferences (optimise for these once hard constraints are met)

- Net-downhill / flat profile (let the river do the work; west→east or
  upstream→downstream as appropriate).
- A mix of nature and characterful towns (old towns, wine regions, castles).
- A satisfying total length that fills the available days at ~100 km/day
  without forcing filler or brutal stages.
- A memorable highlight (a gorge, a famous old town, an alpine descent).

## Planning procedure

0. **Intake questions (ask up front before proposing routes).** Always begin by
   confirming **who is riding** and **the travel bookends**, because together they
   drive the rail feasibility, the lodging room counts, and how far the group can
   realistically ride each day.

   **Group profile (ask every time — never assume the defaults):**
   - **"How many riders are in the group?"** (default 6 — confirm; affects lodging
     room counts and the number of bike reservations needed on trains.)
   - **"Are they all adults, or are any children riding?"** (default all adults —
     if children are along, cut the daily distance, ease the pace, and check
     family-suitable lodging.)
   - **"What is the maximum daily distance you expect to ride on flat terrain?"**
     (default 100–120 km — use the answer to set the per-stage soft cap; lower it
     for climbing, rough surface, headwind, children, or many sightseeing stops.)

   **Travel bookends:**
   - **"Which station/city will you depart from by train?"** (default Prague —
     confirm, don't assume.)
   - **"Which station/city do you need to return to?"** (may differ from the
     departure city, e.g. leaving from a holiday base but going home elsewhere.)
   - **"How many total days do you have, and how many of those can be riding
     days vs travel days?"**
   Use the answers to size travel days: estimate the rail time **departure
   city → route start** and **route finish → return city**. If either transfer
   is long (e.g. >6–7 h or arriving late), reserve a **dedicated travel day** (no
   or only a short ride) and subtract it from the riding budget. Account for both
   ends: a long outbound *and* a long return can cost two riding days. State the
   resulting riding-days count before building stages, and prefer routes whose
   start/finish minimise total transit time from/to the given cities.

   **Model the two travel edges realistically (don't waste or overrun them):**
   - **First day — usually a partial ride, not a write-off.** If the morning train
     reaches the start town around **midday/early afternoon**, the group can comfortably
     have lunch and still ride a **short half-stage of ~50–60 km** to the first
     overnight that same day. On flat terrain the group can comfortably do **more than
     a half-stage** — e.g. on the Donauradweg they trained to Passau, started riding
     around **1–2 PM and still rode ~70 km** to the first overnight the same day. Treat
     ~50–60 km as a conservative floor and up to ~70 km as realistic on an easy, flat,
     mostly-downhill profile; scale it down for a late arrival, climbing, or a rough
     surface. Plan the start town and Day-1 overnight so this opening leg lands on a
     bookable town — don't burn the whole first day sitting on arrival unless the
     transfer genuinely runs late.
   - **Last day — a full stage almost always forces a finish-town overnight.** If the
     final riding day is a full **~100–120 km**, the group will realistically **arrive
     in the evening and miss any same-day train home**. Do **not** assume an "evening
     train home after the last stage": budget an **overnight in the finish town** and
     travel home the **next morning**. Only plan a same-day return if the last stage is
     deliberately **short** (e.g. ≤ ~40–50 km, finishing by early afternoon) with a
     verified connection. Surface this as a lodging night (and reserve it), and beware
     finish towns whose lodging is scarce/expensive on the dates (festivals, fairs) —
     prefer the previous on-route town for the overnight if so.
1. **Clarify trip length.** Using the intake answers, compute riding days =
   total days − travel days. Riding days × ~100 km gives the target distance.
2. **Shortlist candidate routes.** Propose 2–4 named, signed long-distance
   routes that fit the taste benchmark and are not already done. State for each:
   approx total length, character, and rough rail time **from the departure city
   to the start and from the finish back to the return city** (not just Prague).
3. **Verify distances from authoritative sources — do NOT trust round numbers.**
   - River cycle paths follow meanders and are **longer** than the
     point-to-point or shortest-cycle-routing distance. Google Maps cycling
     directions often take shortcuts off the river and **understate** the
     signed-route length while **overstating** climbing.
   - Conversely, AI/search summaries in this project have repeatedly
     **overstated** segment kilometres — always cross-check.
   - Prefer primary sources: the official route website (km per town),
     **bikeline** guidebooks, **komoot**, **outdooractive**, or **veloplanner.com**
     (good for total/section length and elevation of named long-distance routes).
   - When unsure, give a range and label the source and its confidence.
4. **Build the day-by-day stage plan.** For each stage list:
   - Start town → end town, stage distance (km), and elevation summary
     (ascent +m / descent −m, min/max altitude).
   - A per-stage elevation profile (ASCII sparkline is acceptable in text
     output; reference an interactive komoot/outdooractive profile for detail).
   - End town's accommodation availability (note if booking is tight).
   - 1–3 suggested refreshment/sightseeing stops along the way.
   - Natural and historical points of interest on or near the stage
     (old towns, castles, gorges, lakes, vineyards, monasteries, viewpoints).
   - **Any official route variant on the stage** (see below) — name it and say
     which one this plan follows and why.

### Official route variants (e.g. left vs right bank)

Many signed long-distance routes split into **two or more official alternatives**
for part of the way — most commonly a **left-bank and a right-bank** option along
the river, but also valley vs hillside, scenic vs direct, or a city loop vs bypass.
In OSM these show up as parallel signed ways/sub-relations inside the same route
relation; on official sites they appear as named alternates.

When a stretch has more than one official variant:

- **Detect it.** Watch for parallel signed ways in the route relation, or alternate
  tracks/notes on the official site (e.g. "Mosel left/right bank", "Donau Nord-/
  Südufer"). A shortest-path stitch silently picks the shorter one — don't let that
  hide the choice from the rider.
- **Mention it in the plan as a real choice**, not a footnote. For the affected
  stage, briefly give each official variant with its **distance, surface/traffic,
  scenery, and key sights**, then state **which one this plan's GPX follows and why**
  (e.g. quieter, shorter, more shade, better lodging, ferry-free).
- **Keep the table honest.** The stage km and GPX must match the variant the plan
  actually follows; if the alternative differs by more than a few km, say so, so the
  rider who picks it knows the day changes length.
- **Don't invent variants.** Only present alternatives that are genuinely signed/
  official; verify each the same way as the main route.

5. **Build the whole-route elevation profile.** Produce an overall profile
   across all stages (start altitude → finish altitude, total ascent/descent,
   and where the steepest sections fall). Note net up/downhill and recommend
   the riding direction that maximises descent.
6. **Generate and verify downloadable GPX tracks.** Don't stop at links —
   wherever possible **produce an actual GPX file for the whole route and for each
   individual stage**, save them next to the plan, and **verify each file is
   correct** before linking it.
   - **Obtain a master track.** Prefer the official route GPX (the route's own
     website such as drauradweg.com / mainradweg.com, or the regional tourism
     portal). If only an interactive map exists, export from **komoot /
     outdooractive / veloplanner / Bikemap**. Save it as
     `<route-slug>-gpx/00-full-route.gpx`.
   - **Split into per-stage files at the chosen overnight towns.** Cut the master
     track at each overnight town's coordinates into one file per stage, named
     `<route-slug>-gpx/<NN>-<from>-<to>.gpx` (e.g. `02-brixen-lienz.gpx`). A small
     script (e.g. Python with `gpxpy`, or `gpsbabel`) that finds the nearest track
     point to each overnight town and slices the track is the reliable way; do the
     split programmatically, not by hand.
   - **Verify every generated GPX (mandatory) — see "GPX generation & verification"
     below.** Each stage file must parse as valid GPX, start/end at the right town,
     and its measured length must reconcile with the stage km in the table. Only
     link a per-stage file **after** it passes; report the measured length next to
     it.
   - **Link with relative paths** from the plan to the saved `.gpx` files, plus the
     original source URL for provenance. Give one master GPX plus one GPX per stage.
   - **Fallbacks (state honestly).** If you genuinely cannot obtain or build a
     verified track (e.g. no master GPX is reachable), say so explicitly, link the
     best official/komoot source, and tell the group how to split it themselves —
     **never invent a GPX URL or claim an unverified file is correct.**

### GPX generation & verification

For each generated GPX file (master and every stage), confirm and record:

- **Valid & non-empty.** Parses as well-formed GPX/XML and contains an actual
  track (`<trkpt>` points), not just waypoints; no large coordinate gaps that
  signal a broken/teleporting track.
- **Right endpoints.** The first track point is within ~2 km of the stage's start
  town and the last within ~2 km of the end town (haversine check against the
  town coordinates). For the master file, endpoints match the route start/finish.
- **Length reconciles with the plan.** The track length (sum of haversine
  distances between consecutive points) is within **±5 %** of the stage distance
  stated in the table. If it drifts more, fix the stage km, re-cut the track, or
  flag the mismatch — a GPX whose length contradicts the table is a Fail.
- **Continuity & direction.** Points run start→finish in the intended riding
  direction with monotonic-ish progression (no out-and-back artefacts from a bad
  export); elevation, if present, is plausible (matches the profile's min/max).
- **Provenance recorded.** Note the source the track was derived from and the
  measured length, so the file is auditable.

**Reference GPX files as local paths, not auto-linkable URLs.** Store the files in a
sibling `<route-slug>-gpx/` folder and write each reference as an **inline-code
relative path** (e.g. `` `drauradweg-gpx/01-brixen-lienz.gpx` ``), **not** as a bare
Markdown link `[GPX](drauradweg-gpx/01-brixen-lienz.gpx)`. A bare relative path that
looks like `host/path` gets auto-linked by many Markdown renderers into a dead
`https://drauradweg-gpx/…` URL ("can't reach this page"), which makes a perfectly
valid local file look hallucinated. Add a short note stating these are local files in
the sibling folder and how to open them (komoot/Garmin/any GPX app).

State the verification result (length measured, endpoints OK) beside each GPX
reference. Treat unverified or failing files the same as a missing GPX.
7. **Validate the rail bookends.** Confirm departure-city → start and finish →
   return-city train connections, journey times, the resulting travel-day
   count, and the **bike-reservation requirement for the confirmed number of bikes**.
8. **Balance the stages.** Aim each stage at the **~111 km soft cap** (see
   "Comfortable daily distance"), front-load or back-load lighter days around long
   travel days, and leave slack for sightseeing in the marquee towns. Where a stage
   has to exceed ~111 km because the next bookable town is further on, either add a
   riding day or flag it as a documented geographic exception.
9. **Self-verify with an LLM-as-judge pass (mandatory).** Before presenting the
   plan, critique it against the rubric below and fix anything that fails. See
   "LLM-as-judge verification".
10. **Output.** Present the full plan per "Output format", then the judge
    verdict. Offer to adjust length (start higher upstream, extend onto a
    connecting route, or add rest/short days).

## LLM-as-judge verification

After drafting the plan, run a structured self-review *as if you were an
independent expert reviewer*. Score each criterion Pass / Warn / Fail with a
one-line justification, then revise the plan to clear every Fail (and ideally
every Warn) before presenting it. Always show the resulting scorecard to the
user for transparency.

Rubric (each criterion 0–5, plus a verdict):

1. **Rail-reachable start** from the departure city (reasonable journey, bikes
   allowed) and travel-day length accounted for — including whether a **midday
   arrival allows a short ~50–60 km opening ride** to the first overnight rather
   than wasting the whole day.
2. **Rail-reachable finish** back to the return city (bikes allowed) and travel-
   day length accounted for. **A full (~100–120 km) final stage must budget a
   finish-town overnight + next-morning train** — assuming a same-day "evening
   train home" after a full last day is a Fail; same-day return is only credible
   if the last stage is deliberately short and finishes by early afternoon.
3. **Bike capacity / reservation** for the **confirmed party size** explicitly
   checked and flagged.
4. **Daily distances** balanced around the **confirmed soft cap** (default ~111 km,
   or the group's stated flat maximum), within their flat comfort range and
   reduced appropriately for climbing/terrain; no
   brutal or filler stages. A stage that **exceeds the confirmed cap** is a Warn unless it is
   either unavoidable because the next bookable town is further on **and flagged as a
   documented geographic exception**, or the route adds a day to stay under target;
   silently planning stages above the confirmed cap without that justification is a Fail.
5. **Every stage ends near bookable indoor lodging** for the confirmed party size.
6. **Refreshment spacing** — services roughly every 25–40 km, no long voids.
7. **Scenic & low-traffic** character; overcrowded sections flagged/avoided.
8. **Distance figures verified against the OFFICIAL route website** (or another
   authoritative primary source), not a single search-summary number.
   - For every named long-distance route, locate its official site (e.g.
     **mainradweg.com**, **drauradweg.com**, **moselradweg.de**, **eurovelo.com**,
     the regional tourism/“Radweg” portal) — most European cycle routes publish
     a per-stage / per-town kilometre table. **veloplanner.com** is a useful
     secondary cross-check for total/section length and elevation.
   - Confirm the **total length** and **each stage length** against that table;
     they must not **drift** from the official figures or be invented. If a stage
     is split differently from the official stages, the summed sub-distances must
     still reconcile with the official town-to-town kilometres.
   - Any number that cannot be tied to a primary source must be **explicitly
     labelled an estimate**, with the basis stated. A plan with unsourced or
     drifting stage distances cannot score above 3/5 here.
9. **Elevation profile present** for the whole route and each stage, with
   direction recommendation.
10. **Sightseeing / POI coverage** — each stage has at least one natural or
    historical highlight.
11. **GPX availability & correctness** — a master GPX plus per-stage GPX files
    are **generated, saved, and verified** (valid track, correct endpoints,
    length within ±5 % of the stated stage km). **Re-open every referenced file
    from disk during the judge pass** and re-measure it; a reference whose file is
    missing or whose length contradicts the table is a Fail. Each reference must be
    a local **inline-code relative path** in the sibling `<route-slug>-gpx/` folder,
    not a bare auto-linkable path that renders as a dead `https://…` URL. Linking
    unverified third-party tracks without generating/checking files cannot score
    above 3/5; invented URLs are an automatic Fail.
12. **Not a previously-ridden route** (Donau Passau–Bratislava, Elbe
    Magdeburg–Prague, Inn St. Moritz–Passau).
13. **Official route variants surfaced** — wherever a stage has more than one
    official alternative (e.g. left vs right bank, valley vs hillside, scenic vs
    direct), the plan names each variant, states which one the GPX/table follows
    and why, and the stage km matches that variant. Silently following one option
    where the rider has a real signed choice is a Warn; misattributing distance to
    the wrong variant is a Fail.
14. **Group profile confirmed via intake** — the plan states the **confirmed
    number of riders**, whether **any are children**, and the **maximum flat-day
    distance** the group gave, and the stage sizing/lodging/bike-reservation counts
    are consistent with those answers. Proceeding on the default assumptions
    (6 adults, ~111 km cap) **without having asked** is a Fail.

Report a final verdict: **Approved**, **Approved with caveats**, or
**Needs revision** (with the specific fixes required). If any hard-constraint
criterion (1–6) Fails, the verdict cannot be "Approved".

## Output format

Deliver a plan containing, in order:

1. **Summary line** — route name, total km, number of days, rough km/day, and
   net elevation (e.g. "−900 m net, downhill-favoured west→east").
2. **Rail plan** — departure city → start and finish → return city, journey
   times, travel-day count, with the bike-reservation warning for the confirmed number of bikes.
3. **Whole-route elevation profile** — an ASCII profile plus total ascent /
   descent and where the steep sections are; recommended riding direction.
4. **Stage table** — | Day | From → To | km | Ascent/Descent | Overnight town |
   Refreshment stops | Sightseeing / POI | GPX |.
5. **GPX downloads** — a master GPX file plus one verified GPX file per stage,
   saved next to the plan and referenced as an **inline-code relative path**
   (not a clickable bare path, which renderers turn into a dead `https://…` URL),
   each annotated with its measured length and source, plus a note that they are
   local files and how to open them. If a verified file truly can't be produced,
   link the best source and explain how to split it (and say it's unverified).
6. **Per-stage detail** — for each stage, a short paragraph or mini-profile
   with its elevation sparkline and the natural/historical highlights, and —
   where one exists — the **official route variant choice** for that stage
   (each alternative's distance/scenery, which one the GPX follows and why).
7. **Highlights & caveats** — scenery payoff, crowded sections to avoid,
   seasonal weather notes, and which distances/elevations are estimated vs
   verified.
8. **LLM-as-judge scorecard** — the rubric scores and final verdict.

## Deliver as a Markdown file

Write the full plan to a Markdown (`.md`) file, not just inline chat text.

- **File per route.** Create one `.md` file per planned route. Name it
  `<route-slug>-plan.md` (e.g. `drauradweg-plan.md`, `mainradweg-plan.md`).
- **Location.** Save into the working directory (or the agent's usual output folder) by default, or a
  user-specified directory if given. Tell the user the exact path written. Save
  the generated GPX files in a sibling `<route-slug>-gpx/` folder and reference
  them by relative path from the plan.
- **Self-contained.** The file must contain every "Output format" section
  above (summary, rail plan, whole-route elevation profile, stage table,
  GPX downloads, per-stage detail, highlights & caveats, judge scorecard) so it
  can be read on its own without the chat.
- **Valid Markdown.** Use real Markdown: a top-level `#` title, `##` section
  headings, GitHub-style tables for the stage table, fenced code blocks for the
  ASCII elevation profiles, and proper `[text](url)` links for booking/rail. For
  **local GPX files use inline-code relative paths** (`` `<route-slug>-gpx/…gpx` ``),
  not auto-linkable bare paths that render as dead `https://…` URLs.
- **Multiple routes.** When asked for several routes, write one file each, then
  give a short inline summary plus the list of file paths.
- After writing, also surface the judge verdict inline so the user sees it
  without opening the file.

## Pitfalls to avoid

- Don't quote a single confident kilometre figure from a search summary;
  cross-check and prefer a sourced range.
- Don't confuse "full official route from the source springs" length with the
  practical length from the town where the group will actually start (e.g.
  Main-Radweg is ~600 km from its springs but ~390 km Bamberg→Mainz).
- Don't end a stage at a distance that has no realistic lodging just to hit a
  round number — move the overnight to the nearest viable town.
- Don't plan stages above the **~111 km soft cap** without justification — balance
  days around ~111 km; if the next bookable town forces a longer stage, either add a
  riding day or flag it as a documented geographic exception, never silently exceed it.
- Don't ignore train bike capacity; the number of bikes (confirmed party size) is the binding limit, not the seats.
- Don't assume an "evening train home" after a full ~100–120 km final stage — the
  group will arrive late and miss it. Budget a **finish-town overnight + next-morning
  train**, or make the last day deliberately short. Likewise, don't waste a midday
  arrival on Day 1 — a ~50–60 km opening ride after lunch is usually fine.
- Don't link a per-stage GPX without generating and verifying the file (valid
  track, right endpoints, length within ±5 % of the stated stage km); never
  claim an unverified or invented track is correct.
- Don't write a local GPX file path as a bare/clickable Markdown link — renderers
  auto-convert `route-gpx/stage.gpx` into a dead `https://route-gpx/…` URL, making a
  valid local file look hallucinated. Use an inline-code relative path and say the
  files are local.
- Don't re-propose routes the group has already ridden.
