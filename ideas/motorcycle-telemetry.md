# Motorcycle telemetry (idea, 2026-10-10)

His bike: **2025 Honda CBR500R**; added a **Suzuki GSX-R750** in 10-2026 (lean-angle data is the obvious use). He thinks of it as a test platform, even off-track. Idea: a Pi
with sensors, logging rides. "Interesting, useful or not, probably not."

## Why it matters

The first hardware idea with a **reason built in**: a platform he cares about and rides anyway. The
kit stalled because it was buying to learn. This is buying to answer a question about his own bike.

It lines up with syllabus week 8 (compute, interfaces, sensing): IMU and GPS over I2C, SPI, and
serial; sample rates; logging. It also lines up with the telemetry work he's already done and the
race engineer (same analysis skills, a real vehicle).

## Real-world lessons it would force

Vibration, power loss corrupting the SD card, GPS dropouts, mounting, heat, rain. These are exactly
what simulation leaves out.

## Safety rules (non-negotiable)

- **Self-contained and battery-powered first.** Don't splice into the bike's wiring.
- Mount it so it can't come loose into anything that moves.
- No screens and no fiddling while riding. Review the data afterwards.
- Leave the bike's own electronics alone until he's researched them. It may have a diagnostic port;
  read-only, and only once he knows what it does.

## His first answers (10-10)

- **Tire pressures and temperatures.** Pressure: Bluetooth TPMS sensors exist, and reading them from
  a Pi is a contained project. Temperature: an IR sensor aimed at the tire, which is harder to mount.
- **Lean angle**, but the peg feeler already marks the physical max. The more interesting signal is
  lean against speed (cornering efficiency) and how close he runs to the limit.
- **Parking-lot cone practice: the best use case.** Low speed, repeatable, comparable runs, like laps
  on a tiny track. Catch: consumer GPS is accurate to a few metres, coarser than the cones. Fusing
  IMU and GPS is state estimation (syllabus week 18, Kalman filters) with a reason.
- **Frame sliders are bought, not installed.** He's unsure how much fairing or frame work they need.
  Install them before pushing harder in cone practice. A shop install is a fine answer.

## What he wants to see after a ride (answered 10-10; confirmed 10-17)

**Cornering efficiency**: lean angle against speed, and how close he runs to the limit, for
cone practice. That defines the first build. (On 10-17 I asked this again as if it were open;
he'd already answered it.)

Design and parts are his. Flight-instructor terms.

## Deer detection (12-04, idea from a drive)

His rule so far: a deer standing still by the road stays put; a moving one is the threat, and by the
time eyes see it, it's too late. Open: a sensor's job is then to see the mover *before* the
headlights do (thermal reaches well past low beams). Known context, not yet discussed with him:
factory thermal night vision with animal detection exists on some BMW/Audi/Cadillac models; none on
bikes. Hard part is the threat call (heading, distance at ~250 ft stopping from 55), not the camera.
Deer often travel in groups: one crossing means more may follow. His design.
