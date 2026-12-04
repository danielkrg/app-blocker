# 3. Home screen is a hold-to-block dial, not a preset list

Date: 2026-12-04

## Status

Accepted

## Context

The home screen is where a user starts, extends, and manages [[preset]]s and
[[block]]s. The original interaction notes assumed a **list of preset rows**
(press-and-hold a row to start, swipe a row for edit/delete, a per-row progress
bar). Before committing to that, we built a throwaway UI prototype with three
structurally different home screens and drove the core interactions
(hold-to-start, create, extend) on a phone:

- **List** — the spec-faithful rows.
- **Cards** — a grid of focus tiles, each holding to charge a ring.
- **Dial** — a single large dial for the focused preset, presets as tabs, swipe
  to move between them.

The question was "what should this look and feel like?", not "does the state
model work?". The **Dial** felt best: one deliberate action in the centre of the
screen matches the product's intent (reduce fixation, make blocking a single calm
gesture), and it reads clearly at a glance. The list and card variants were
rejected.

## Decision

The home screen centres on a single **dial** showing one focused preset.

- Presets are **tabs** across the top (name only; running preset = green
  outline); **"+" and settings are fixed in the top-right**; a new preset never
  requires scrolling the tab strip.
- **Swipe** left/right (and tabs/dots) moves between presets.
- **Press-and-hold the dial for 1 second** starts a block; the ring fills during
  the hold and drains as the block runs.
- The dial face reads **"HOLD TO BLOCK"** when idle and **BLOCKED UNTIL / HH:MM /
  TAP TO EXTEND** when running (end shown as a clock time, no "+1" marker).
- **Editing is reachable only from the info block and only while the preset is
  idle** — a running block can't be edited (can't remove apps or weaken the rule).
- **Long-press a tab** reveals a delete ✕ (with confirmation); a running preset
  can't be deleted.
- **Settings** is a single lightweight sheet (Appearance, 24-hour time), not a
  full menu.

Full interaction detail lives in
[ui-interactions](../notes/ui-interactions.md). The prototype itself is the
primary source, parked on branch `prototype/home-ui`
(`prototypes/dial-ui-prototype.html`).

## Consequences

- The spec and tickets target the dial model; the list/card sketches are
  abandoned and should not be revived without a new decision.
- "A running block can only get stricter" is enforced in the UI itself: no edit
  and no delete path touches a live block, and extend is add-to-end only.
- The dial is static text plus a progress ring, consistent with the deferred
  decision *not* to ship a live lock-screen countdown — the in-app ring is the
  only moving indicator, and it lives inside the app, not on the lock screen.
- Swipe-between-presets and long-press-to-delete are gesture-driven; they need
  deliberate implementation and testing on-device (the prototype proved the feel
  in mobile web, not in SwiftUI/Expo).
