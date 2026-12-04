# DCS mission trainer (idea, 12-04)

**Built 12-04 on the PC ("just build it"):** local repo `C:\Users\chris\dcs-mission-trainer`. Its `docs/notes.md`
holds the state and the open calls; this file keeps the original idea and his design.

Started on a phone chat 12-04; **handoff for a PC session**, where he'll give Claude access to his current
Liberation mission. Log: [ta-notes/sessions/2026-12.md](../ta-notes/sessions/2026-12.md) 12-04.

## Why

His rule (12-04): "put a project in your hobby and that just ignites it all" (Ride Finder → riding, Soma →
iRacing). He wants DCS to be *his* experience, not someone else's game. He wants to be in a story: an
auto-generated campaign. Liberation already generates it, so **the gap isn't the campaign; it's being
trained for the missions it hands him.**

## Where he is

- Flying the **F-16** now. F-18 done before; doesn't want to relearn it.
- This week: **cold start and JSOW drops.** He hasn't flown a Liberation mission yet. He waited because he
  didn't want to go in hoping he knew what he was doing.
- Related, separate: **DCS Flight Lead** (12-02), local repo `C:\Users\chris\dcs-flight-lead`, a Lua mod for
  better AI decisions. Its handoff is in its `docs/notes.md`.

## His design so far

1. **The campaign is do-or-die.** If he dies, the campaign restarts.
2. **Practicing on the real mission "feels like cheating."** So the plan has two parts:
   - **Scouting report:** what he'd know before takeoff.
   - **A rough look-alike mission as practice:** the same kind of mission, but not the real one.

This matches the real-world model: an intel brief, then training against similar threats, never the real
target. He got there himself.

## Open, his calls

- **Mode:** is this "just build it" or instructor mode? Ask first. The design is his either way.
- **What goes in the report?** Target type, threats (SAM types and positions), weather, terrain. Should it
  hold only what a real pilot would know?
- **How close is the fake?** The same target and threat types at a new spot? Or the threats vary too?
- Name, repo, and whether it lives in dcs-flight-lead or a new repo.

## First steps on the PC

1. Have him show the current Liberation campaign and the generated mission. Look before touching anything.
2. **Never modify his campaign save or the generated mission.** Read copies only, since death means restart.
   Find where Liberation keeps saves and the `.miz` it generates on his machine; don't assume paths.
3. Find out what a `.miz` holds (it's a zip with Lua tables: units, waypoints, weather). See what a scouting
   report could be built from, then put the two open design questions above to him.
4. Check that DCS and Liberation are closed before changing any file they use.
