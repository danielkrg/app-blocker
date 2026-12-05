# UI interactions (validated by prototype, feeds the spec)

Interaction detail for the home screen and core flows, validated in a throwaway
UI prototype on 2026-12-04. The home screen is a single **hold-to-block dial**
(see [ADR 0003](../adr/0003-home-screen-is-a-hold-to-block-dial.md)); the earlier
list-of-rows sketch is superseded.

**Prototype (primary source):** branch `prototype/home-ui` (file
`prototypes/dial-ui-prototype.html` is the chosen design; `home-ui-prototype.html`
holds all three explored variants). Published for on-device feel:
dial = `claude.ai/artifact/QqopmAFYY4ifEuRD6sM47R`,
3-variant = `claude.ai/artifact/Py9giGY4yQsJncGZjDSN89` (private to the owner).

## Home screen — the dial

- One [[preset]] is in focus at a time, shown as a large central **dial**.
- **Preset tabs** run horizontally across the top: **name only**, no secondary
  line. The focused tab is highlighted; a tab whose preset has a running
  [[block]] gets a **green outline**.
- **"+" is fixed in the top-right** (next to a settings gear) so a new preset can
  be created without scrolling the tab strip.
- Below the tabs, an **info block** shows the focused preset's `name · N apps ·
  time rule`.
- **Pager dots** under the dial echo which preset is in focus and are tappable.

## Moving between / editing / deleting presets

- **Swipe left / right** across the hero (dial included) moves between presets;
  it rubber-bands at the ends. Tapping a **tab** or a **dot** also selects.
- **Edit**: tap the **info block** (name / apps / time). This is the *only* edit
  entry point. It is **disabled while that preset's block is running** — a live
  block must not have apps removed or its rule changed (strictness; a running
  block can only get stricter). The edit affordance's space is reserved even when
  hidden, so the dial does not shift between idle and running.
- **Delete**: **long-press any tab** to enter delete mode — a **✕ badge** appears
  just outside the top-right corner of each deletable tab. Tapping ✕ asks for
  confirmation. A preset with a **running block shows no ✕** (a block can't be
  cancelled). Tapping anywhere else leaves delete mode.

## Starting a block

- **Press and hold the dial for 1 second**; the ring fills as you hold. Releasing
  early cancels.
- After the hold completes, if the resolved end lands on a later calendar day, a
  **popup warns** before the block starts (once started it can't be shortened or
  cancelled).

## Dial states

- **Idle:** the face reads **"HOLD TO BLOCK"**.
- **Running:** the face reads **BLOCKED UNTIL / HH:MM / TAP TO EXTEND**, where
  `HH:MM` is the block's end **clock time** at the large size and the two labels
  are small caps. No "+1" marker for a next-day end — the start-time popup already
  warned, and the ring communicates progress. The ring drains to empty as the
  block ends. A block ends on its own, silently.
- `HH:MM` honors the 24-hour setting.

## Create / Edit preset (bottom sheet)

- One sheet serves both create and edit.
- Fields: **name**; **apps**; **time rule**.
  - *Apps* opens Apple's `FamilyActivityPicker` (the prototype uses a stand-in
    grid of toggles; the real picker returns opaque tokens with names/icons).
  - *Time rule* is a segmented choice of **Countdown** or **Until-time**:
    - **Countdown:** quick chips (15 / 25 / 30 / 60 / 90 / 120 min) plus an exact
      hours+minutes wheel. Max 24h.
    - **Until-time:** a clock wheel (12-hour with AM/PM, or 24-hour per setting);
      shows whether the end lands today or tomorrow.

## Extend (tap a running dial)

- Bottom sheet with two tabs: **Quick** and **Custom**. A **running total** shows
  at the top, and the sheet **always displays the resulting new end time**.
- **Quick tab:** rows **15 min / 30 min / 1 hour**, feeding one shared running
  total. `+` on the right of a row adds that amount; `−` on the left subtracts it
  and **appears only when the running total already exceeds that row's value**.
  Labels are centered as a block with aligned left starts; there is **no per-row
  counter**.
- **Custom tab:** an hours+minutes wheel.
- Extend is **add-to-end only** (never shortens), bounded by the rolling **24h
  ceiling** (end never more than 24h from now); the sheet shows "24h max" when the
  ceiling is reached.

## Block shield

The full-screen cover the OS shows in place of a blocked app. Validated in a
throwaway UI prototype on 2026-12-05 (see
[ADR 0004](../adr/0004-block-shield-is-a-quiet-shield.md)). It is **not a screen
we lay out** — Apple's `ShieldConfiguration` is a fixed stack (icon → title →
subtitle → up to two buttons), a static snapshot with no animation. The design
is only the content of those fixed slots.

**Prototype (primary source):** branch `prototype/shield-ui` (file
`prototypes/shield-ui-prototype.html`). Published for on-device feel:
`claude.ai/artifact/QMzQhfykbWEJtb39suiGgF` (private to the owner).

Settled shield (the "Quiet" strategy):

- **Icon:** `hourglass` SF Symbol, tinted with the brand accent (the app icon
  itself can't be drawn on the shield).
- **Title:** "This can wait".
- **Subtitle:** `{app} is blocked until {time}` — `{applicationOrDomainDisplayName}`
  and `{userDefaults:blockedUntil}`.
- **Primary button:** "Okay" → dismiss to Home. Fill derived from the brand accent.
- **Secondary button:** "Add more time" → opens the app on the **Extend** sheet;
  stricter-only (add-to-end, bounded by the 24h ceiling). No shield button ever
  unblocks or shortens a [[block]].
- **Background:** translucent surface over a system blur — light =
  `.systemMaterial` (lavender-white), dark = `.systemThickMaterialDark`
  (indigo-charcoal).

**Theme:** the shield mirrors the app's single Appearance setting; app and shield
are always the same theme. All shield colors derive from **one brand accent + a
surface per theme**, written by the main app to the shared App Group and read by
the shield extension — a two-knob re-skin. The time shown is static (refreshes
only on reopen); under overlap it may be another covering block's end (ADR 0002).

## Settings (gear, top-right beside "+")

- A **single lightweight sheet**, not a full menu or screen. Current items:
  **Appearance** (System / Light / Dark) and **24-hour time**; both apply live.
- Decision: keep settings as one sheet until an item needs its own sub-pages (for
  example the deferred Screen Time passcode "hard mode"). See
  [deferred-features](deferred-features.md).
