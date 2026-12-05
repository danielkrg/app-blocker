# 4. The block shield is a calm "Quiet" shield within Apple's fixed layout

Date: 2026-12-05

## Status

Accepted

## Context

The [[shield]] is the full-screen cover the operating system shows in place of
a blocked app. It is **not a screen we lay out**: Apple's `ShieldConfiguration`
is a *fixed* vertical stack (icon → title → subtitle → up to two stacked
buttons), rendered once as a static snapshot — no custom views, no animation,
no tick. The only fillable slots are `backgroundColor`, `backgroundBlurStyle`,
`icon` (an SF Symbol `UIImage`, **not** the app icon, which is unavailable in
the shield extension), `title`, `subtitle`, `primaryButton` (label + background
color), and `secondaryButton` (label). The app name is available via
`{applicationOrDomainDisplayName}`; a per-block "blocked until" time is read
from `{userDefaults:blockedUntil}` written to the shared App Group. See
[screen-time-api](../research/screen-time-api.md).

Because the layout is fixed, the design question was never "what structure?" but
"what tone, color, icon, and — given a running [[block]] can only get *stricter*
— what do the (at most two) buttons do?" We built a throwaway UI prototype with
four structurally honest strategies and drove them on a phone:

- **Quiet** — calm, low-stimulation; leans into the product's reduce-fixation intent.
- **Status** — utilitarian, information-first.
- **Commitment** — accountability / tough-love framing.
- **Preset-tinted** — carries the blocking preset's color and name.

## Decision

The shield uses the **Quiet** strategy, settled as:

- **Icon:** `hourglass` (SF Symbol), tinted with the brand accent.
- **Title:** "This can wait".
- **Subtitle:** "{app} is blocked until {time}" — resolved from
  `{applicationOrDomainDisplayName}` and `{userDefaults:blockedUntil}`.
- **Primary button:** **"Okay"** — dismisses to the Home screen. Its fill is
  *derived* from the brand accent (a low-opacity tint).
- **Secondary button:** **"Add more time"** — opens the app on the Extend sheet.
  This is the only action offered beyond dismissing, and it can only make the
  block **stricter**. No button ever unblocks or shortens a block.
- **Background:** a translucent surface over a system blur — light =
  `.systemMaterial` (lavender-white), dark = `.systemThickMaterialDark`
  (indigo-charcoal).

**Theme:** the shield mirrors the app's single Appearance setting (light/dark);
the app and the shield are always in the same theme. All shield colors derive
from **one brand accent plus a surface per theme**. In implementation these few
values are written by the main app to the shared App Group and read by the
`ShieldConfigurationDataSource`, so re-skinning is a two-knob change (accent +
surface), not an edit scattered across the shield code.

Full interaction detail lives in
[ui-interactions](../notes/ui-interactions.md#block-shield). The prototype
itself is the primary source, parked on branch `prototype/shield-ui`
(`prototypes/shield-ui-prototype.html`).

## Consequences

- The shield is a **static snapshot**: it cannot tick. The "until" time only
  refreshes when the app is reopened (and even that is reportedly flaky). This
  is consistent with the deferred decision *not* to ship a live lock-screen
  countdown — nothing about the block animates.
- Under [[overlap]] the OS best-effort matches the opened app's token to a
  covering block, so the time the shield shows may occasionally be a different
  covering block's end than the latest one (see [ADR 0002](0002-overlapping-blocks-most-restrictive-wins.md)).
  The block itself still correctly lasts until the latest end.
- The icon must be an SF Symbol supplied as a `UIImage`; the real app icon
  cannot be drawn on the shield.
- "Add more time" routes from the shield back into the app's existing Extend
  flow; it reuses that sheet and its add-to-end / 24h-ceiling rules.
- There is deliberately **no close-early / unblock affordance** anywhere on the
  shield — the only escape remains withdrawing [[authorization]] in Settings,
  left unsignposted (MVP strictness).
