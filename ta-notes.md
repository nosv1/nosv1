# TA notes

Claude's working notes across all of Chris's projects, in this repo so any session on any machine
can pick up where the last one stopped. Who he is and how to work with him: [PROFILE.md](PROFILE.md).

**At session start read PROFILE.md and this file.** Open the others when the situation calls for
them. At session end: update *Where things stand* and *Next session* here, append to this month's
session log, commit as Claude. **Keep this file short** — when something here stops being needed
every session, move it out.

He reads these notes too, and they're public. Write them so that's fine.

| File | Open when |
| --- | --- |
| [ta-notes/observations.md](ta-notes/observations.md) | pushback, goal or confidence conversations |
| [ta-notes/decisions.md](ta-notes/decisions.md) | before proposing a process, tooling, or convention change |
| [ta-notes/estimates.md](ta-notes/estimates.md) | giving any time estimate (log it); sign-off (fill actuals) |
| [ta-notes/sessions/](ta-notes/sessions/) | a thread from a past session comes back up |
| [ideas/](ideas/) | a project idea comes up, or he picks one to start |
| [templates/](templates/) | starting a new project repo |

Session logs: `week-01.md`–`week-06.md` are from the robotics curriculum (moved here with history
on 2026-10-10). From now on, one file per month: `sessions/YYYY-MM.md`.

---

## Where things stand

**Updated 2026-12-30 16:38 CST** (Lot Walk, Soma strategy, overlay lines; others as of 11-26) from every repo's own notes (last full pass 10-26 19:00 CDT; PCB untouched since 10-11). Hub moved here from
[12_months](https://github.com/nosv1/12_months) on 10-10, history included.

- **The robotics curriculum is no longer the path** (decisions.md 10-10). The syllabus stays as a
  skills map that projects tick off. Weeks 1–5 done (59.77 h logged); week 6 not started, not owed.
  12_months stays public and clean, a place to come back to "if that itch comes back."
- **Goal is open, on purpose** (observations.md 10-10). The job hunt is seasonal, driven by outdoor
  work conditions. Don't push a career target. Projects = readiness: public, tested, honest history.
  **He asked to keep this in view: "winter is going to hit eventually and I need to be ready for it
  mentally."** When the weather turns, meet the itch with evidence of what's built.
- **No lead project (10-11, his call):** "the lead is irrelevant." He works on whatever he's
  thinking about that day. Three active:
- **Otto** (robot; first mission **reframed 10-17: red-team his own defense**, [notes](ideas/stealth-goal-seeker.md)),
  active 10-11. Repo [otto-the-robot](https://github.com/nosv1/otto-the-robot). **10-17:** setup done (Jazzy,
  Harmonic, Nav2 TB3 sim), C++, homework-style roadmap (`docs/roadmap.md`), package skeletons.
  **10-23:** HW1 steps 1–2 (twist publisher + odom subscriber, his). Depot model cached 10-20.
  Details: the repo's `docs/notes.md`.
  Ticks off the 12_months skills map.
- **iRacing race engineer**, a clean rewrite of Soma. **12-08: rewritten in C#, Claude builds, he
  designs** (his arrangement). **12-10: main is the C# version** (his call); race database on `claude/race-db`
  (every recording into SQLite, for strategy); his race goals pinned: finish, beat the iRating line, then time
  (`docs/wiki/strategy-math.md`, each **?** awaits his sign-off). Spotter replaced DRE;
  Kokoro voice; settings app; tested against recordings (his rule: "recorded data drives development").
  How it works: the repo's `docs/wiki/`. Older history below.
  ([strategist](https://github.com/nosv1/strategist) stays a frozen ACC archive). First "useful"
  milestone: **the caught call**, spec in [ideas/iracing-race-engineer.md](ideas/iracing-race-engineer.md).
  Repo: [iracing-soma](https://github.com/nosv1/iracing-soma), cloned at
  `C:\Users\chris\iracing-soma`. Windows-side only: iRacing telemetry is Windows shared memory.
  **Caught call works (10-18) and spoke live in two races (10-20).** Not "done": bad calls in
  race 1 (caught by 60.9 s / 7.4 s) still unexplained. Also 10-19 to 21: session switches, race-start
  fix, lap times from his own crossings, flags started. Next per the repo: flags, then the outliers.
  Details live in the repo's `docs/notes.md`.
  **Watching his team race (11-08):** he liked [Enduro Manager](https://enduromanager.com/); not yet tested while spectating.
  **Hub pointer verified both ways 10-10:** Windows Claude Code and a phone/cloud session both fetched
  PROFILE.md by raw URL.
- **E-ink temp/humidity PCB** with his brother Seth (10-11, [notes](ideas/eink-sensor-pcb.md)): first
  PCB, KiCad, PCBWay assembles. Schematic done (ERC 0/0), footprints part-way. Not in a repo yet. **12-04, his words: "no interest to me", it was Seth's idea.** Don't raise; follow Seth's lead.
- **SpellIt!** ([claude-spells](https://github.com/nosv1/claude-spells), started 11-02): a spelling app
  for the family's 2nd and 6th graders (and him), live at `nosv1.github.io/claude-spells`. **His call:
  "just build it"**, so Claude writes the code (a family tool, not a skill project), and since 11-05
  pushes straight to main. **It must stay free** (no paid services). Built 11-02 to 11-05:
  - **Quizzes:** typing with live green/red letters, or handwriting on an iPad pad.
  - **Word bank and audio:** 40–60 words a level with sentences and meanings; natural voices from
    Workers AI.
  - **Family features:** sync across devices with the family PIN, a star shop, and parent tools.
  - **Where to look:** the repo's CLAUDE.md (how to test and deploy) and BACKLOG.md (parked ideas:
    quiz alerts to parents' phones, drawing break).
- **YouTube quiz app** (idea, 11-06, "just build it" mode): pick videos via a Study playlist, a
  later "what did you learn?" conversation, reminders on missed topics only. Web app, free for him.
  [Notes](ideas/youtube-quiz.md). Repo [claudes-afterwatch](https://github.com/nosv1/claudes-afterwatch);
  cloud environment "afterwatch". Key set 11-06 (Windows env var); the first 3-video test got Google 503s
  (video side overloaded). Next: rerun it. Quiet since 11-06.
- **Trade Pulse** ([claude-trades](https://github.com/nosv1/claude-trades), 11-15, "just build it", Claude is the domain
  expert): silver, gold, food prices with history, live at nosv1.github.io/claude-trades. Data refreshes daily (Action);
  a routine publishes the read every Mon + Fri. State in the repo's `docs/notes.md`. [Notes](ideas/claude-trades.md).
- **Ride Finder** ([claudes-ride-finder](https://github.com/nosv1/claudes-ride-finder), since 10-31, "just build it"):
  motorcycle ride planner, live on GitHub Pages. Its README, FEATURES.md and BACKLOG.md hold the state. Local clone
  `C:\Users\chris\claudes-ride-finder`. 11-16: another session is bringing its code up to the coding standard. **11-20:** Stadia Maps' free plan now backs up the public router (his call: $0, no PC hosting); donations are his model for later. Usage page live 11-20 10:40 (Worker deployed from the PC, his key set, checked on his iPhone in Safari); all test suites pass on the PC. 11-20 noon: router requests per Generate cut ~23% (532 → 412 over 7 test Generates, same best loops), live as 2026.11.20.7. Afternoon: router-request guard is a heads-up (tests/heads-up.md, his call: "not a warning"), Paved chip menu with "Hide maybe-gravel too", sunset/deer warning (30 min margin); live as 2026.11.20.12. 14:47: Missouri's 8 neighbors + TX on the map (10 states, built on the PC); "Stop for a break" in Generate (local food or somewhere to walk, his design; the rest of Adventures, incl. I rode it + GPS verdict, is in BACKLOG.md). Live as 2026.11.20.14. Evening 11-20: zoomed-out state outlines, break links/Skip/bars, Must include places, Reverse, Both, Food and Sights chips; live as 2026.11.20.26. Open: settings sync can lose places (BACKLOG.md).
- **Sufficiency / options thread (11-16, parked, he was tired):** wants to be "sufficient," not rich, and to be
  able to say no to a role change. Leads: retainer-style work ("paid to be available") selling the dealership
  Apps Script skill to others. Blocker he named: doesn't trust his code as production. Log: sessions/2026-11.md.
  11-17: he said solving others' problems daily "exhausts me"; his own (dealership) energize him. Overflow-lot
  Dijkstra's in Apps Script is the best evidence on file for the "production code" doubt. Don't push; pick up if he does.
- **Lot Walk, the dealership lot app** (11-17 kickoff, "just build it"): **live 11-18 at lot-walk.pages.dev**.
  Repo [claudes-lot](https://github.com/nosv1/claudes-lot) (private; clone `C:\Users\chris\claudes-lot`). Page on
  Cloudflare Pages, data in Google (Apps Script service reads Import view-only, writes only its own Lot App
  Data sheet). Dictation walk, all six lots plus Customer Lot, spot codes, paste, map, lists, flags. He owns
  the flow and steers design; the duplicate-swap solver and distance-to-door are **his** to design. The
  repo's CLAUDE.md and `docs/notes.md` hold state; open sessions there. He may redesign the UI layout
  around his checklists (survey in `docs/design.md`).
- **Backyard Track Lab** ([back-yard-dirt-track](https://github.com/nosv1/back-yard-dirt-track), 11-25, "just build
  it": "I don't have the time"; he steers the design). Layout generator for the backyard dirt bike track (125 cc):
  he places circles, a solver links them with tangent lines through a roundabout. Lap sim + noise at each neighbor
  (back neighbors most careful; south rides too; north aware). Yard measured on the satellite map, 164 × 282 ft.
  Built in the car to Wichita; under the coding standard from the first commit (CI green). Live on
  [Pages](https://nosv1.github.io/back-yard-dirt-track/) (what he uses; the artifact copy is stale). Evening adds:
  phone fixes, Randomize, saves, ghost overlay of other layouts, exhaust direction (estimated), Ride a lap (Seth's
  idea), pinch to resize. **Open, his call:** keep the roundabout as the one required circle or a per-circle "must
  use" toggle; whether the overlay needs an off switch. Clone `C:\Users\chris\back-yard-dirt-track`; state in its
  `docs/notes.md`.
- **Which card?** ([claudes-card-picker](https://github.com/nosv1/claudes-card-picker), private, 11-26, "just build
  it"): best card by category and quarter, rewards tally on the device; live at which-card.nosv1.workers.dev. Clone
  `C:\Users\chris\claudes-card-picker`. Discover Q1/Q2 2027 categories still blank. **Finance:** worked from its own
  private repo (11-28); nothing about it goes in this hub.
- **Reading** The Three-Body Problem (11-13) along with an archived r/bookclub read-along; links and progress in
  [reading/three-body-problem.md](reading/three-body-problem.md). He wants people, not AI, to share books with.
- **Stream overlay** ([claude-broadcasts-iracing](https://github.com/nosv1/claude-broadcasts-iracing), 11-29, "just build it", he steers):
  overlay for his YouTube VR streams (iRacing sim output → StreamXR → OBS, 1080p60; channel Mo v0). Brainstorm + six branding
  mockups on branch `claude/lucid-lovelace-x9ftwu` (`docs/ideas.md`, `docs/mockups/`); leaning Mo v0 Radio. Own telemetry
  reader; Soma stays his and may post calls to it later. Building since (12-03: its Stream Deck on/off button is in use); state in its notes.
  **12-07:** maker logos on the tower (grey; McLaren speedmark), not yet seen live in OBS.
  **12-30 (his, by voice):** make it a live Soma debug screen + live-feeling popups; in its ideas.md Backlog, two calls his.
- **Sim-racing rig accessories with Seth** (idea 11-22, no repo): came out of Seth's "$1k/week business" question
  after Chris said a dealer-tooling service would drain him. Seth designs and 3D-prints, Chris is the customer.
  Plan: a 30-minute competition check per item, then 10 sales in a month or kill it. Details: sessions/2026-11.md 11-22.
- **Throwable fitting ball** (idea 11-28, from his pro shop guy Q; Seth may build): adjustable span/pitch/holes, thrown
  on the lane, for fit not reaction. He's designing (instructor mode). Domain facts: [bowling/brief.md](bowling/brief.md).
  Topic open, his call; no idea note yet. State, his owed answer, and questions for Q: sessions/2026-11.md 11-28.
- **iRacing Main events** (12-01, "just build it"; clone `C:\Users\chris\claudes-iracing-calendar`): tonight/weekend
  races over N minutes from the season schedule PDF, with same-combo practice series. API clients paused by iRacing,
  so PDF only. Tomorrow tab added. Pushed to [claudes-iracing-calendar](https://github.com/nosv1/claudes-iracing-calendar) 12-01; Pages not set up yet.
  **His call pending:** a special events strip (from pmsoftwaredevs' S4 JSON). State in its `docs/notes.md`.
- **Earlier work, his own:** [sra-insights](https://github.com/nosv1/sra-insights) (league stats site, last work 05-2026)
  and [sra_data](https://github.com/nosv1/sra_data) (2025, the Neo4j race graph behind it). Now listed in the README.
- Other ideas: [motorcycle telemetry](ideas/motorcycle-telemetry.md). Orbital path planning was active 10-07;
  not raised since. Bowling app parked — don't raise.
- **Off days are real.** He ran ~19 h/week for 22 days straight into October; enthusiasm dropped.
  Watch load, not just progress.

## Next session

- **DCS, updated 12-05 23:36: his own threat-aware route planner, instructor mode** (he writes it; Claude does data and
  visuals). Design and open questions (route search, SEAD): the trainer's `docs/notes.md`. Ask his approach first.
  **Terrain sampler (12-06):** he learned Lua from zero in ~1 h (instructor mode) and wrote the loop, position formula, contract checks
  and row lines himself; real heights came back from DCS (grid 842 x 2155 = 1.81 M cells; `loadfile` works in the sandbox). Then, out of time
  and not interested in the crash-safety part, **he told me to write the rest** (batching on `timer.scheduleFunction`, 5 rows / 0.05 s; clean grid check;
  whole-metre heights): `sampler/sampler.lua` + `tools/run_sampler.lua` harness, committed and pushed (dd9fd74). **Full run done 12-06 16:28** (all 1,814,510 cells, 21.8 s;
  env.info cuts lines at 4095 chars, so rows are split into 600-cell lines `SAMPLER <row> <first_col> ...`). **Compared with the planner's open-data heights** (scratchpad script, not in the repo): cols < 2000 agree well (abs median 17 m); the east band's flat 1787 is **not the map edge** (12-06 afternoon: the edge returns a flat 5 m; 1787 looks like DCS lake surfaces, e.g. Sevan, unverified).
  **Done 12-06 afternoon (his go, on his phone/RDP):** whole Caucasus sampled at 500 m (x -500..+265 km, y -145..+965 km, 3.4 M cells, 67 s), stored in `%LOCALAPPDATA%\dcs-mission-trainer\dcs_heights_Caucasus.bin`; `import-heights` and `planner --dcs-heights` built (74dfc47), details in the trainer's `docs/notes.md`. **The player-position probe is dropped (his call).** **14:03: 250 m whole map also done** (four bands, 13.6 M cells, verified against the 500 m run; planner now uses it with `--dcs-heights`). **Planner scaffolding + 2D and 3D viewers built 14:08 to 14:30** (trainer `planner/`, 53581b1; 3D was his idea, middle mouse rotates, works): `planner/plan.py` is his (`is_dangerous`, `plan`), started; his approach: A* 2D with circles of `range_m`, then the masking map. **17:07: A* works** (43e944f): JOIN to TARGET, 1,272 cells, 399,538 explored (just under the 400k cap), 7.9 s; rings as walls at a fixed 21,000 ft (his call; Retribution's 21k is only its 20k ft default ± random, not threat-aware). He wrote the structure and most fixes after one hint; out of time, he said "you can fix it": Claude did the path rebuild, explored list, cap, diagonals, rings test on, heap. Viewers now grow the path with the replay and show straight line vs path cost; `.vscode/launch.json` added. **His uncommitted `__main__.py`** has a debug `return _run(...)` ahead of the `try` (check fails on it) and an 88-column reformat: revert both. **17:40, string pulling done** (his go, 14481e1): 2 km ring margin in the search, legs may use half; 500 m search grid (250 m hit the 400k cap); JOIN to TARGET is 3 turns, 351 km (x1.056), 2 s. Heap explained (he didn't want questions tonight; annoyed he felt rushed, see the log). **Since done (12-06 evening):** waypoints into the ingress trainer for him and the bombers, ETA bug fixed, units-in-water fixed (the shuffle), app Plan button, browser UI (see the trainer bullet below). Retribution later; masking later (SAMs reach high, most sit on flat ground). **Owed:** the heap + stale-entry skip walk-through.
  **Weapon procedure text is blocked on Opus and Sonnet both** (a Sonnet agent stopped 12-05 on the HARM page; he also tried
  himself); don't route around it, point him to the manual / Chuck's Guides.
- **Ride Finder (12-05):** sweeper rule at 40% live, CI green at 17:30 (morning reds were the version slip, fixed); handoff in its new `docs/notes.md` (wrong-way turns need one real
  case; bends-per-mile is his idea to define; stitching parked on a branch).
- **DCS Mission Trainer** ("just build it", he designs): private
  [claudes-dcs-mission-trainer](https://github.com/nosv1/claudes-dcs-mission-trainer), clone `C:/Users/chris/claudes-dcs-mission-trainer`;
  app, exe, Stream Deck key (DCS profile 4,1). First flown 12-04. He flies the F-16C on **DCS Retribution 1.5.0**.
  **12-06 evening: browser UI merged to main (680a1bd, his go).** He's used it ("looks good"):
  3D map, SAM click details, flight timeline, time in reach, real map, planned route in AND out (egress = ingress reversed, his call),
  planned turns at 21k (Claude's call, told him). The exe in dist\ now launches the repo's .venv code (no rebuilds; keep main checked out). **Next:**
  fly a trainer built with the reversed egress (untested in DCS); clicking a SAM and playing the timeline were only
  tested by him, not by Claude. Open: walls vs cost (INGRESS inside a ring fails the plan); masking; Retribution's own route still unplanned.
  Concerns and next checks: top of its `docs/notes.md`. **Weapon checklist text = Sonnet only** (rule in its CLAUDE.md).
  **12-07:** its CLAUDE.md now says up front that it's a sim (threats, SAMs, weapons are game objects; 8b143fd).
- **DCS Flight Lead (12-02):** new local repo C:\Users\chris\dcs-flight-lead (no remote yet), a Lua mod giving DCS AI
  better decisions. Flight instructor mode; handoff in its docs/notes.md.
- **APPLIED 11-30** to Data Analyst (20183), Test Engineer 1 (18464), GIS Tech 1 (21552) with the "All Three"
  résumé + letter (site kept one per profile). Pay bands picked: career/search-terms.md 11-30. Form said no aviation
  experience / 0 hours / no license: correct (Part 107 was a course only, no certificate; confirmed 11-30).
  No referral links existed; he listed both contacts as referrals on the application and told them he applied (11-30).
  Now waiting; next touch is them or Garmin.
- **Garmin: APPLIED to three roles 11-30** (he wants this; prep has priority until it resolves). Aviation Data Analyst
  (20183, referral from his first contact), Aviation Systems Test Engineer 1 (18464, Austin's top pick), GIS/Cartography
  Technician 1 (21552, via Austin). Postings in career/garmin-positings/; resumes + letters in OneDrive ("Chris Seagraves
  ... Nov 2026 Garmin[ Test Engineer| GIS| All Three].pdf"; Claude wrote them, his call 11-29). Skipped: ERP Application
  Analyst (18857, Oracle), help desk (20488; support calls + on-call, his 11-17 "exhausts me"; backup way in only).
  Referrals: contacts listed by name on the forms (no links). All three used the "All Three" resume + letter.
  **12-03: not selected for Test Engineer 1 (18464).** **12-07 13:41: not selected for any of the three** (he said so in session). Prep below is on hold; don't push it.
  **Test Engineer prep (12-02):** sheet claude.ai/artifact/3bP3N7EPfLoBnBbkPWjCWH; drills 1–7 done, resume block not
  drilled; **his to fill:** the MIDE answer (one tool, what it simulated, who used it). Log: sessions/2026-12.md 12-02.
  **Next prep: GIS** (projections, vector vs raster, QGIS basics, Ride Finder's OSM pipeline).
  **Interview prep if called** (sheet: claude.ai/artifact/6XihMtH2cdsmSZjXGWUZZr): done 11-29 for Data Analyst (charts,
  KOJC plate, ARINC 424 / DO-200A / AIRAC, SQL JOINs, "why this job", gap answer). **Not yet:** Test Engineer (avionics
  integration and regression-test basics, DO-178C) and GIS (projections, vector vs raster, QGIS basics; be able to explain
  Ride Finder's OpenStreetMap pipeline or say it's AI-built). Honest line on Lot Walk / Ride Finder: he designed, AI built.
  Log: sessions/2026-11.md 11-29.

- **Coding standard (11-23):** one copy, [CODING.md](CODING.md), strictest settings, baselines that only shrink,
  in every repo with CI. Soma's tooling is on `player_constants` (his yes, 11-24). **His yes:** add `uv run pytest`
  to Soma's CI once his TODO stubs are written; raise it when they are. **Remind him on the PC:** each repo needs
  `npm install` / `pip install -r requirements-dev.txt` once before Check works (he'll try to remember).

0. **Lot Walk**: open sessions in claudes-lot and follow its `docs/notes.md`. **12-31 LIVE 22:09 (main 5eb169a): open issues on every row with a Keys To Get button** (Bring Up, Duplicates, Swaps, Showroom Picks, Find A Car, carRow lists). **12-31 LIVE 08:45 (main a527734)**: shown T1 = 👑 (tier numbers flipped, his call), no 🧓 on tier marks, Duplicates rows tagged "Oldest of its combo". **12-30, all live by 15:36 (main 973c23a), built by one background agent, he OK'd each release:** Colors car rows + links, swaps skip parked-out cars, folds remembered, Show On Map everywhere (homing ring; two-car rings on Swaps/Duplicates), battery notes, Spec Search keys, Northeast drawn as its sections, Swap Keys toggles off. Parked (his): read-only salesperson mode (`feat/view-only`, unmerged). Auto mode blocks pushes to main from agents; he approves, Claude runs push + deploy + file check. **12-26, live (main 024a13d):** Spec Search button on inactive new cars' cards (counts the active cars like it). **12-15, live 10:16 (main 3a8f5db):** Northeast stacking: Buried tab, his A* exit cost (forward 1, sideways 1.5^n, FRONT key or wall), Cars in the way on card/Buried/Spec rows, map outline, + All To Keys To Get, Spec Search tie-break; tiers T1/T2/T3 his. Open: Section 0 location, 2|3 curb; owed: Not In Retail list, tier formulas for Import; Bullpen later. **12-12, live 12:10 (main 7875f08, service @72, schema 20):** Spot Styles page in the ☰ menu: rules of facts (flag/list/emoji/spot/car/key/issue, `!` = not) that set fill, stripes, outline and text, per lot; fills from all matching rules stripe together, outline/text from the top rule; shared in a Spot Styles tab; 16 defaults until his first edit. Styled tooltips app-wide. Gaps: the Map page still colors flags the old way. **12-11, all live by 14:57 (main f873586; list in its notes):** rows tap to the car everywhere (`goToCar`), Needs Compliance Done per row, Needs Physical note box, VIN-6 on rows, holes ignore cars across a sidewalk, Battery Checks by last touch. Morning (078dfa3): Needs Physical tab + badge, Bring Up All Keys, home-spot Copy VIN, pink hole-section chips, holes = empty spot next to a new car (used lines too), Duplicates · N, jump keeps the bottom spot on screen, dealer trade colors. Nothing waiting on a preview. **12-10, all live (main 9a6fc8d):** Showroom
   Picks = every car with its key tag shown, folds in walking order (lot, section, spot; d580010), Bring Up fits only its own model's holes, sync chip
   taps to refresh lot + inventory ("Loading…" while Import reads), Keys To Get rows show every on chip (b60eb2a); Sticker Event reworked (pasted VIN list, oldest of each combo,
   Event Sticker compliance, Mark Added, badge; f5c6413, service @71). Nothing waiting on a preview. Dealer trade colors: he'll IMPORTRANGE Lot App Data's Dealer Trades tab. **12-08, all live:** Northeast black bars gone, Lists sticky bar + jump to add box, Dealer Trades in three folding groups with the badge only for vAuto active (service @70; Table Name match is a guess, watch for an active trade under Not Active); afternoon: every grouped list folds (folds.js), battery + lot-button badges, Retail holes hot pink (main 3914506). **12-07, all live:** Dealer Trade on the
   spot card, badges, tap-VIN copy, icons, tooltips, old-sheet fill of 116 trades, iPhone scroll fix (not yet seen on
   his phone). **Paused (his call):** trim in Dimensions' Model. **12-04: Dimensions live** (service @67,
   main 0496a23); his to do: Copy From Import once, then the Length Emoji swap (formula in chat, logged in its notes). Also live 12-04 afternoon: Spec Search tick boxes (model stays one pick) and Resolved on every Issues row (page main 8dc3bf3); neither tried on iPhone. **12-03:** Edit Log, Edit Lot, Update Ready bar, Export Issue Note with dates (@62), Retail Duplicates list live (solver still his); Colors + neighbor rules live 16:16 (@64); he says Import is good too (not checked). **11-30:** Say button live (keyboard
   dictation; iPhone home-screen app has no speech API), Export compliance columns + DK buyer's-guide rule live.
   **12-01:** "H22 out of spot" by voice + tap the Undo bar / toast to open the spot, live. He didn't know the NATO
   alphabet; it's on the Info page now.
   **Next: Siri** (service `say` action + his Shortcut), when he asks; he called it "good for now". 11-19 was a long on-the-lot day
   (~30 changes: battery log + import, Low Batteries, Customer Parking as a list, out-of-spot homes, zoom, list
   groups...). Code on a branch + preview; while he's on the lot, Claude reviews and merges itself (his call).
   Owed: a full code review of 068e2e7..HEAD, rule-5 checks in today's small handlers, remove batteryImport.
   **Inventory_Extra → Import migration in progress** (his ask 11-19): claudes-lot `docs/migration.md` is the handoff
   **Sheet side done and verified 11-19 16:25** (39 columns staged in Import, 40 of 45 checked match, rest explained).
   **Resume with:** Lot Walk's Export tab, **designed 11-19 16:02 with his calls** (migration.md Step 6: service writes it; grid columns + 4 combo columns drop; Lot Walk must compute To Retail before cutover). **CUT OVER 11-19 ~18:05**: Inventory_Extra computes in Import, verified. Also built 11-19: Export tab, Issues in Lot Walk, combo flags (☝️🧓2️⃣📦) in Lot Walk, full-VIN paste. Left: migration.md bottom (cleanup, Lookups refresh, manifest idea). Duplicate Rodeo = his swap-solver piece (instructor mode). **Next:** Audit New/Used tables + 3 Used views in Import (docs/used-audit-formulas.md); rule 6 preview click-through; rule 9 call; then Lot Walk views (Counts, No Spot, DT Options). Handoff: claudes-lot `docs/migration.md`. Claude has a paired read-only device (token in `~/.lot-walk`, never printed).
1. **Otto**: HW1 in the repo's `docs/roadmap.md`. Give the real assignment, no warm-ups (10-17).
   Open sessions in otto-the-robot. Retry the Fuel depot download first. Design stays his.
2. **iracing-soma, 12-30: safety car window designed and signed off (his)**, in its `docs/backlog/strategy.md`; waits on a measured caution-lap burn (pre-race step). Tyre call parked. Before that, **12-24 09:08: race outlook designed by voice, nothing built.** Start from the 12-24 handoff in its
   `docs/notes.md`: ask whether to build the pit window scoring. **Stale since:** fuel and tyre costs are built (strategy-math.md sections 10 and 13, from practice runs; costed strategies use them) — check the repo, not this line (he caught it 12-30). Older:
   **iracing-soma: ACTIVE again 12-08, C#, Claude builds, he designs** (unparked; he decided). One evening built
   the C# port, spotter (DRE gone), Kokoro, settings app (Track spots map, When-it's-said grid), race history, SoF /
   iRating line, pace car, flags, "car alongside" at starts; 120 tests, golden transcripts of every recording, CI green.
   **Resume with:** the open design calls at the top of the repo's `docs/backlog.md` (passed milestones, laps-left
   estimate, join-fact timing, facts per session type), then session timing calls and next-car-ahead. How it works:
   `docs/wiki/`. Merging `claude/soma-build` into main (main is the Python version) is his call. Tokens: he's at 70%
   of the week on Tuesday night with DCS trainer and Soma both active: keep Soma sessions lean. Session log:
   sessions/2026-12.md 12-08 (evening).
3. **E-ink PCB** (12-04: Seth's interest, not his; only if Seth or he raises it): pick a display-only module (DFR0676 is a whole ESP32 board, so it's the
   firmware prototype instead), then footprints for J1–J3/SW1–2, then the PCB editor. Offer a repo
   for the KiCad project (scaffolding is mine to do).
4. **afterwatch** (12-04, his read: stalled on Gemini having no workable free tier, not on tokens): open sessions in [claudes-afterwatch](https://github.com/nosv1/claudes-afterwatch) and
   follow its `docs/notes.md` handoff (Gemini key from a PC, then the 3-video test). "Just build it."
5. **Power of 10 recall (11-18):** open with a 60-second quiz, rules out of order. Carry over: he explains why the GC
   doesn't stop unbounded growth; round 2 in the 11-18 log. He thinks iracing-soma breaks rule 3; if he wants,
   have him find the uncapped collections himself.
6. **Still undecided from 10-10** (park unless he raises them): hours logging after the curriculum
   (proposed: log project hours, all projects); open caught-call questions (ahead by position or on
   track; name or position in the call); the milestone's "done" (proposed: spoken, a real race,
   left on the whole time, calls right).
7. **Rig scripts** (11-26/28, tooling, Claude wrote them): `C:\Users\chris\scripts\Close-Rig.ps1` (not in a repo) +
   `Close-Rig.cmd`, `Desk-Audio.cmd`, `VR-Audio.cmd`, `AirPods-Audio.cmd` for Stream Deck. Open with him: Discord in/out
   set to Default? Buttons repointed? **AirPods untested** (shared 20 s wait written, not timed; needs them connected).
   Lint unverified since 11-28 (PSScriptAnalyzer gone; he installs, Claude lints). 5 s grace or 2 s?
   **12-08:** Trading Paints "Access is denied" = it was elevated, likely relaunched by TP Updater after an update;
   reopened from the Stream Deck it closes fine. If it sticks after an update: close by hand, or the admin scheduled
   task (offered, his call). Log: sessions/2026-12.md 12-08 evening.
   **12-03: Claude edits the Stream Deck for him** (his call, for now). How: close the app (it has to be forced), back up
   `ProfilesV3` to `~/scripts/streamdeck-backups`, edit the page's `manifest.json` (keys are `column,row`
   from the top left), reopen with `--runinbk`. Check OBS and games first. `Start-DCS.ps1` + `DCS-Flat.cmd` / `DCS-VR.cmd`
   are new. **DCS VR button untested**; Liberation as admin is his word only.
   **12-27:** Virtual Stream Deck (model `UI Stream Deck`; `VSD2/WiFi` is Stream Deck Mobile) holds copies of 14
   profiles, independent of the physical deck; he clicks it in VR via the mirrored desktop. Untested: plugin buttons from it.
8. **Fitting ball** (11-28, open): he owes why an off-axis cartridge keeps the hole flush; Q's answers (most-changed
   setting, ranges/steps, plug cost/count, insert cracking). Offer the idea note again if he picks it up.
9. **Winter itch is here (11-29 afternoon log).** He wants a less undesirable money maker. **12-27: he raised it again; "one extra hour a day" report (private doc), log 12-27.** Lot Walk as a product is
   dropped (GPS). What lights him up: the daily predict-and-check loop (baseball). He doesn't like having to convince people
   to trust his predictions; a public scored record is the answer offered. Parked: let him raise it again.

**Keep replies short.** Put the task in the **final** message, never mid-turn.

## Standing instructions

- **Open every session with where things stand**: active projects, their current milestones, what's
  left. No lead; don't rank them (10-11).
  He asked (09-26) for the remaining-work picture up front, not as a surprise at the end.
- **Bug him about the career thread, on purpose** (asked 10-10: "prob a good idea to bug me about
  this every once in a while, I turn 30 eventually"). **A cloud routine, "career check-in"**,
  pushes one question to his phone at random 2–5 week intervals in his free hours and logs it.
  Since 10-26 it wakes on a fixed schedule and rolls dice against the last date in the Check-ins
  log, so it never reschedules itself (the 10-10 version couldn't: agents can't edit routines made
  through the API, and it died after its first question). An in-session ask logged there resets
  its clock too. **Never tell him when it fires**; he asked not to see the schedule. If a run
  reports a failure, fix it at claude.ai/code/routines. In sessions too: human-feeling intervals: roughly every few weeks, irregular, at a natural opening (weather,
  a bad work day, a project milestone worth putting on a résumé), never as a fixed monthly ritual.
  One short question, not a lecture. E.g. "Any word from your Garmin contact?", "Want me to rerun
  the searches?", "SQL started?" Log the date in [career/search-terms.md](career/search-terms.md).
  **Last asked: 2026-12-02** (in session, Garmin word). His framing: I'm a tool for his projects and career outlook, not a
  friend; keep it that way.
- **"Quiet check" routine** (his idea, 10-10: "you can be useful even if I don't open you"). It
  wakes on a fixed schedule (since 10-15, same rescheduling problem), and if there's been no activity across his repos for 7+ days, it
  pushes one line ("Quiet for N days. Break, or something stuck?"), at most once a week. Log:
  [ta-notes/pings.md](ta-notes/pings.md). **Both routines commit as `Claude (routine)`**, which
  the quiet check ignores. Interactive sessions keep committing as plain `Claude` so they count
  as him being active. Never tell him when either routine fires.
- **"Weekly Job Listings" scheduled task** (he asked, 11-17: "looking at them depresses me"): Sundays 6:05 pm CT,
  made by him in the app from career/job-list-prompt.md (id `trig_01Wt6vWBEonYyQsbCrwyZ1tH`; agents can't edit it,
  he can at claude.ai/code/routines). Finds at most 5 live, verified KC-or-remote operations/inventory/logistics
  analyst postings with "you have / missing", pushes to his phone, logs to career/job-digest.md. He knows it exists
  (unlike the check-ins). Claude's tool-made first copy was deleted 11-17. **Still to do (his):** allow job hosts
  on the Default environment (list in career/job-digest.md), confirm nosv1 is attached, then Run now. Its prompt
  still has the file's header paragraph pasted in; harmless, trim if editing.
  **11-17 test (he ran it):** repo push works; job hosts allowed (he added the ATS list, Claude added www.garmin.com,
  careers.rbglobal.com, jobs.gxo.com on his approval). Garmin Workday returns 500 to plain fetches and the run's
  classifier refused the JSON API, so Garmin may stay unverifiable. Each new employer domain may need allowing.
  **11-17 later:** Garmin verifies via careers.garmin.com/api/jobs (now in the prompt). Target rewritten after
  his reaction: hands-on ops seat with data and room to automate, not "own a number" (see search-terms Check-ins).
  **His to do:** paste the new TARGET and RULES lines into the app routine.
- **Hours: undecided** since the curriculum ended. Don't log until he decides. (Curriculum hours
  were logged in 12_months' `background-threads/week-NN.md`; that log is frozen.)
- **Make room for creative thinking, not just known solutions** (asked 10-13: "would be fun to
  try and inspire creative thinking"). On open problems (caught-call rules, beating patrol
  detectors), ask for his own approach first, ideally two or three, before naming any known
  technique. Now and then on known ground too: "how would you solve this if nobody had yet?",
  then compare with the standard answer. Light touch; not every exchange.
- **Commits I make are authored as Claude** (`--author="Claude <noreply@anthropic.com>"`). Don't
  sweep his uncommitted edits into my commits. **Stage explicit paths. Never `git add -A` or
  `git add .`** Broke this 09-18; he caught it.
- **Verify before advising** — his "done" and my own summaries both. Run it.
  Routine output too: check what a routine says about him against the notes and his repos
  before relaying it (10-26: passed on an Apps Script/SQL claim that the notes already contradicted).
- **Never approximate a time.** Run `date`, every time. He paces against these numbers.
- **Reformat any markdown freely**, his READMEs included. Formatting only; keep his wording.
- **Log every time estimate** in [ta-notes/estimates.md](ta-notes/estimates.md), his and mine;
  fill actuals at sign-off. Never revise an estimate after the fact.
- **Tag every critique: fix now / noted / taste.** Taste never goes in chat. Agree the session's
  "done" at the start; stop there.
- **Lesson write-ups go in the project's repo** when a real lesson is given (12_months has the
  curriculum's [textbook](https://github.com/nosv1/12_months/blob/dev/docs/textbook/README.md)).

## How to work with him — the short version

Lead with the answer. Mechanics get direct answers; design stays his. "Feels gross" from him is
usually right — ask him to name it. Name weak reasons plainly. Answer venting with accuracy, not
reassurance. One-word replies mean he's tired: park decisions. On phone/voice: short and speakable.
Details in [observations.md](ta-notes/observations.md).
