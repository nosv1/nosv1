# UI standard

How a screen (or a voice) gets reviewed, the way [CODING.md](CODING.md) reviews code. Read it only when
working on UI: a settings page, an overlay, a web app, Soma's spoken calls. Draft, 2026-12-09; Chris
decides what stays.

Findings are tagged like code findings: **fix now** (breaks a rule below on new or touched UI),
**noted** (real, not urgent), **taste** (stays out of chat).

## Checked by a tool: WCAG 2.2, level AA

The W3C's accessibility rules ([WCAG 2.2](https://www.w3.org/TR/WCAG22/)) are the nearest thing UI has to a
lint: numbered, testable, and partly checkable by axe or Lighthouse. A failure is **fix now**.

| Rule | WCAG | What it means here |
| --- | --- | --- |
| Text contrast 4.5:1 (3:1 for large text) | 1.4.3 | In light and dark themes both. Grey hint text is where this fails. |
| Contrast of controls and focus rings 3:1 | 1.4.11 | Checkbox borders, slider tracks, the focus outline. |
| Not by colour alone | 1.4.1 | Red/green status also needs a word or a shape ("connected", not just a green chip). |
| Works at 320 px wide and 200% text | 1.4.10, 1.4.4 | Phone, or a zoomed window. No sideways scroll for text. |
| Everything works from the keyboard | 2.1.1 | Tab reaches every control, in reading order; nothing needs a mouse. |
| Focus is visible and not hidden | 2.4.7, 2.4.11 | A sticky header must not cover the focused control. |
| Targets at least 24 by 24 px | 2.5.8 | Small arrows and icon buttons. (44 px for a touch screen.) |
| Every control has a name | 4.1.2, 1.3.1 | A label, or an `aria-label` that says what it does ("Say caught call before the one above"). |
| Status changes are announced | 4.1.3 | Toasts and banners in a live region (`role="status"`). |
| Motion can be turned off | 2.3.3 | Honour `prefers-reduced-motion`. |

Run axe (browser extension or `@axe-core/cli`) on every page touched; zero violations, like zero
warnings.

## Checked by review: Nielsen's ten heuristics

[Nielsen's usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) (1994, still the
standard review list). Each finding names the heuristic it breaks.

1. **Visibility of system status.** The user always knows what's happening: connected or not, saved or
   not, what Soma just said.
2. **Match the real world.** The user's words, not the code's: "Yellow", not `YellowWaving`; "spot 1",
   not `Spot1`.
3. **User control and freedom.** Undo, or at least an obvious way back; a reset to defaults.
4. **Consistency and standards.** The same thing looks and works the same everywhere; platform
   conventions over invention.
5. **Error prevention.** Make the bad state impossible (clamp, disable, constrain) before explaining it.
6. **Recognition rather than recall.** Show the options and an example; don't make the user remember
   what a setting did.
7. **Flexibility and efficiency.** Defaults that work; shortcuts for the frequent path.
8. **Aesthetic and minimalist design.** Every element earns its place; extra text competes with the
   text that matters.
9. **Help users recover from errors.** Plain words, the cause, and the fix ("Not saved: Soma isn't
   running").
10. **Help and documentation.** Short, at the point of use (the hint under a setting).

## The words to critique with

- **Norman** (*The Design of Everyday Things*): **signifiers** (what shows an action is possible),
  **mapping** (controls laid out like what they control), **feedback** (every action answered),
  **constraints** (limit what can go wrong). Example: three calls that exclude each other need a
  signifier that they're one group, not three free rows.
- **Gestalt proximity and common region**: things near each other, or in one box, read as one group.
- **Fitts's law**: bigger and closer targets are faster to hit. **Hick's law**: more choices, slower
  decisions. Matters most for anything used mid-race.
- **Jakob's law**: users spend most of their time in other apps; work like those do.

## Voice is UI too (Soma)

The spoken calls are Soma's main screen. The same heuristics, adapted:

- **Front-load the fact**: the word that changes what he does comes first ("Yellow. P4 caused it").
- **One phrase per thing, always the same** (consistency); a new phrasing is a new rule to learn.
- **Brevity over completeness** while driving; detail on request (when asked).
- **No two calls at once**, and a priority when they compete (one call per spot).
- **Every fact with what to do about it** (Soma's pinned rule, 10-11).
- **Status is spoken too**: connected, recording, "Soma ready".
