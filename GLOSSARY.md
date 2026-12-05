# Glossary

The shared vocabulary for this project. Definitions describe *what a term means in the domain*, not how it is implemented.

## Preset

A saved, named template the user creates: a set of apps plus a time rule (a [[countdown]] or an [[until-time]]). Presets are what the home screen lists. Tapping a preset starts a [[block]] from it. Editing a preset (its apps or its time rule) changes only the template — it never changes a block that is already running. There is no "default" preset; every preset is equal in the list. A preset directly owns its own app selection (there is no separate reusable "group").

## Block

A single running instance started from a [[preset]]. It has its own end moment and its own timer, independent of the preset it came from. A block covers the apps it was started with and replaces them with the [[shield]] until it ends. Once running, a block can only be made *stricter* — its time extended or more apps added — never shortened, cancelled, or have apps removed from within the app. Extending *adds to* the end (pushes it later); it can never land on an earlier end, and it can never place the end more than 24 hours from the current moment (a rolling ceiling). An end that falls on a later calendar day is shown as "+1 HH:MM". A block ends on its own when its time elapses (silent auto-unblock). Its remaining time is shown as a bar filled to (time remaining ÷ total block length), which empties exactly as the block ends.

## Countdown

A time rule where the block ends a chosen *duration* after it starts (e.g. "1 hour from now"), up to a maximum of 24 hours.

## Until-time

A time rule where the block ends at a chosen *clock time* — the next time that clock reading occurs, so a time earlier than now means the following day (the user is warned by a popup when the end lands on a later calendar day). Because a clock time recurs every 24 hours, an until-time end is always within 24 hours of the start.

## Overlap

When two active [[block]]s both cover the same app. That app stays blocked until the **later** of the two end moments (the most-restrictive rule). The app can detect and flag overlap by count ("shares N apps with another active block") but cannot name the shared apps, because the operating system hides app identities from it.

## Shield

The full-screen cover the operating system shows in place of a blocked app when the user tries to open it. The user cannot see or use the app behind it. It is shown *per app*: the system presents it for the specific app being opened, so it can name that app ("Instagram — blocked until 3:45 PM") and show the end time of the [[block]] that covers it. Its content is a static snapshot (text, an icon, colors, and up to two buttons) chosen at the moment it appears — it cannot animate or tick, and it refreshes only when the app is reopened.

## Authorization

The one-time permission the user grants, on their own device, that lets this app apply [[shield]]s at all. The user can withdraw it later in the system's Screen Time settings, which immediately ends every [[block]]. This is the one escape route no app can close.
