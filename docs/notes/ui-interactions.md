# UI interactions (feeds the spec)

Scratch notes on interaction detail agreed during design, to be formalized in the spec.

## Home screen — preset list

- Each preset is a **row** showing: **name → app count → duration/until-time**.
- **Swipe left** on a row → **Delete** / **Edit**.
- **Start** = **press-and-hold the row for 1 second**; the row visually "charges up" (fill left→right over the second). Releasing early cancels; completing the hold starts the block.
- After the hold completes, if the resolved end lands on a later calendar day, a **popup** warns the user the block ends the next day.
- **Active** preset rows are highlighted and show the live **progress bar** = time remaining ÷ total block length (a visual countdown, empty at end).

## Create / Edit preset

- Opens as a **bottom sheet** that slides up from the bottom. Same screen for both create and edit.
- Lets the user set: name, apps (opens Apple's picker; reopening shows current apps checked with real names/icons), and the time rule (Countdown or Until-time).

## Extend sheet (tap an active block)

- Tapping an **active** preset/block opens a **popup with two tabs**, swipeable: **Quick** and **Custom**.
- **Quick tab:** three rows — **15 min**, **30 min**, **1 hour** — each with a **−** on the left and **+** on the right. A **running total** is displayed at the top. (Steppers accumulate the amount to add.)
- **Custom tab:** a **roller/wheel time picker** — one wheel for **hours**, one for **minutes**.
- Both tabs have a **Confirm** button at the bottom.
- Extend is **add-to-end** (never shortens), bounded by the rolling **24h ceiling** (end never > 24h from now).
- On confirm: the progress bar updates to the new remaining ÷ new total, and the "blocked until" text updates (cross-day shown as **"+1 HH:MM"**).
