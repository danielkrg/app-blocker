# 1. Block apps via Apple's Screen Time API, run through an Expo dev build

Date: 2026-12-03

## Status

Accepted

## Context

The product blocks the user's chosen apps from opening for a set period, showing a non-dismissable cover (the [[shield]]). The target is iOS and iPadOS. The developer's background is React/JavaScript and the stated preference was Expo (originally hoping for Expo Go's live preview).

On iOS there is no App-Store-legal way for one app to detect or block another app's launch other than Apple's Screen Time stack: **FamilyControls** (authorization + the system app picker), **ManagedSettings / ManagedSettingsUI** (applying and styling the shield), and **DeviceActivity** (scheduling). There is no general background process, no way to observe app launches directly, and no way to draw a custom overlay over another app. This forces several product constraints (see Consequences). The alternative the user had seen elsewhere — user-built Shortcuts automations — was explicitly ruled out as too much user setup.

These frameworks are native and require separate app extensions, so they cannot run in pure managed Expo / Expo Go. The actively maintained wrapper is `react-native-device-activity` (Kingstinct), used via an Expo config plugin and a custom dev build.

## Decision

Build the UI in React Native under Expo, and implement blocking through the Screen Time API using the `react-native-device-activity` config plugin. Ship as a **custom Expo dev client** (not Expo Go). Target iOS/iPadOS 16+ (individual authorization). Develop on a **physical device via local Xcode builds** under the personal capability, and file the `com.apple.developer.family-controls` **distribution** entitlement request at the very start of the project.

## Consequences

- **No Expo Go.** The inner loop is a custom dev client; it keeps Fast Refresh for JS, but native/config changes require a rebuild, and Screen Time features only work on a real device, not the simulator.
- **App selection is Apple's system picker.** The app receives only opaque tokens — it cannot read installed apps or build a custom-styled picker. A [[group]] is a saved set of these tokens.
- **The shield is static.** No live ticking countdown is possible on the shield (only "until HH:MM"-style text, re-rendered on each reopen). A live countdown would require a separate Live Activity, not the shield.
- **The block is friction-only, not unbreakable.** The user can always end it by revoking [[authorization]] in Settings or deleting the app; `denyAppRemoval` is not guaranteed under individual authorization. "Strict" means removing *obvious* in-app exits and adding friction, not a true lock.
- **The distribution entitlement is the schedule's long pole.** Apple approval has run days to over a month through 2026, and no EAS/TestFlight/App Store build can carry the entitlement until it is approved.
- The Kingstinct package is pre-1.0 (v0.6.1), so expect API churn; pin and verify against installed types.
