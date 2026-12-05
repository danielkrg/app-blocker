# Deferred features (parked, not in MVP)

Options we deliberately decided *not* to build yet, kept here so the reasoning and feasibility aren't rediscovered later.

## Live Activity countdown — DEFERRED (user declined for now, 2026-12-03)

**What it would be:** a Live Activity on the lock screen and in the Dynamic Island showing a live, second-by-second countdown and progress bar while a [[block]] runs.

**Why deferred:** the user does not want people *constantly* seeing how much time is left until their apps unblock — an always-visible lock-screen countdown works against the product's intent (reducing fixation on the clock). Revisit only if the user opts in.

**How it could be built if opted in later:**
- It is a separate **Widget Extension** using ActivityKit (`ActivityAttributes` + a Live Activity view), independent of the [[shield]] (the shield itself still cannot tick).
- The main app starts an Activity when a block begins and ends it when the block ends; the countdown renders from wall-clock end-time, so it ticks on its own without the app running.
- Progress/elapsed is derived from start + end timestamps shared via the App Group.
- This is the only surface that gives a true live ticking timer (the original "ticking `xx`" idea); the shield stays static text.

## Screen Time passcode "hard mode" — DEFERRED (optional later toggle)

**What it would be:** require a Screen Time passcode so that revoking [[authorization]] (the one unavoidable escape) needs a code — optionally held via a cooldown or an accountability partner.

**Why deferred:** it adds setup friction that cuts against "as easy as possible." MVP strictness instead = no in-app exit + the Settings escape route left unsignposted.

## Recurring schedules — DEFERRED

Block on a repeating calendar window (e.g. weekdays 9–5) rather than starting now. The native scheduling primitive (DeviceActivitySchedule) supports it; it's a later addition on top of the countdown/target-time model.
