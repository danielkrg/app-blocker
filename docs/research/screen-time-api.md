# Screen Time API + Expo tooling — research reference

Captured 2026-12-03 from research during design. These are implementation-critical
facts that aren't obvious from the code. **Re-verify specifics against the installed
package version** — `react-native-device-activity` was pre-1.0 (v0.6.1) and its API
may shift.

## Frameworks & baseline

- Apple's Screen Time stack (WWDC21, iOS 15): **FamilyControls** (authorization + `FamilyActivityPicker`), **ManagedSettings** (`ManagedSettingsStore` applies shields/restrictions), **ManagedSettingsUI** (`ShieldConfiguration` styles the shield), **DeviceActivity** (schedule windows + usage-threshold events that run an extension even when the app is killed).
- **Target iOS/iPadOS 16+**: iOS 16 added **individual authorization** (`AuthorizationCenter.requestAuthorization(for: .individual)`) — self-focus apps authorize locally, no Family Sharing/parent. iPad = same API surface (test separately; iPadOS 26.x had picker regressions).
- iOS/iPadOS only (not macOS).

## react-native-device-activity (Kingstinct) — the wrapper

- Used via an **Expo config plugin + custom dev build** — NOT Expo Go, NOT pure managed. `npx expo prebuild`; set iOS deployment target 15.1 via expo-build-properties.
- Generates native app extensions: **ActivityMonitorExtension** (DeviceActivityMonitor), **ShieldAction**, **ShieldConfiguration**. (No DeviceActivityReport extension.)
- **Gotcha:** until Apple approves the family-controls entitlement for your bundle IDs, you're limited to **local Xcode dev builds** — you cannot produce an EAS / Expo Dev Client build with the entitlement. Request the entitlement day one.
- Effectively the only mature Expo/RN wrapper; don't copy code from forks (programist78) — APIs differ. Verify against installed TypeScript defs.
- Repo paths: `packages/react-native-device-activity/targets/ShieldConfiguration/ShieldConfigurationExtension.swift`, `.../targets/ShieldAction/ShieldActionExtension.swift`, `.../ios/Shared.swift`, `.../src/index.ts`.

## The Shield (block screen)

- **Static snapshot, no live tick/animation.** `ShieldConfigurationDataSource` is a short-lived extension; it renders once when the app is opened and refreshes only on reopen (reportedly flaky even then).
- **Shown per app:** the four overrides receive the specific `Application`/`ApplicationToken` (and category/webDomain variants), so each blocked app can get a different shield.
- **App name IS readable in the shield extension:** `Application.localizedDisplayName` is populated *only* in this extension context (nil in the main app). The **app icon is NOT** renderable on the shield (no token-image API there); supply a UIImage (SF Symbol) instead.
- Customizable fields only: `backgroundBlurStyle`, `backgroundColor`, `icon` (UIImage), `title`/`subtitle` (`ShieldConfiguration.Label` = text + color), `primaryButtonLabel` + `primaryButtonBackgroundColor`, `secondaryButtonLabel`. No custom layout/SwiftUI/web/animation.
- **Dynamic text:** shield text supports placeholders resolved at render: `{applicationOrDomainDisplayName}`, `{token}`, `{tokenType}`, `{familyActivitySelectionId}`, and crucially **`{userDefaults:someKey}`** (pulls a live value the main app wrote to the shared App Group) and `{asNumber:key}`. → This is how we show a per-block "blocked until" time.
- **Per-selection shields:** `updateShieldWithId(config, actions, shieldId)` + attaching via a `blockSelection` action carrying `shieldId` + `familyActivitySelectionId`; stored under `shieldConfigurationForSelection_<id>` with a global fallback key. At shield time the lib matches the opened token to a selection id.
- **Best-effort matching caveat (by the library's own admission):** "not possible to 100% know which familyActivitySelection an event is triggered for." It prefers app/web over category and smaller (more-specific) selections. Ambiguous when selections overlap → see ADR-0002.

## Shared storage (App Group)

- The lib stores state in a shared App Group `UserDefaults` (configure `appGroup: "group.<NAME>"` + `appleTeamId` in the plugin). Both the shield and monitor extensions read it; JS writes via `userDefaultsSet(key, value)` / reads `userDefaultsGet(key)`. Also an App Group file dir for shield icon images.
- ApplicationTokens are opaque `Codable` blobs; matched via persisted selection sets (and `token.hashValue` for the `{token}` placeholder), not decoded.

## Entitlement (`com.apple.developer.family-controls`)

- **Development/individual:** enable the capability in Xcode/portal; works for local dev + personal-team testing without Apple sign-off.
- **Distribution:** requires Apple approval before TestFlight/App Store AND before any EAS/Dev Client build carries it. Request: https://developer.apple.com/contact/request/family-controls-distribution
- **Approval is slow/silent** (days to 1+ month through 2026) — the biggest schedule risk. Possibly team-scoped now (conflicting reports); safest to list app + all extensions.
- Common errors: "provisioning profile is missing com.apple.developer.family-controls" / "using development version of capability" — regenerate the profile after approval.

## Strictness / bypass reality

- Under individual auth the user can always **revoke in Settings → Screen Time → [app]**, which instantly clears all restrictions. Not preventable. (Opal acknowledges this.)
- `ManagedSettingsStore.application.denyAppRemoval = true` (iOS 16) can block deletion, but **not guaranteed under `.individual`** auth (only reliable under `.child`), can block ALL apps' deletion, and has "stuck" reports.
- An app **cannot reliably detect revocation while backgrounded**.
- Device clock drives schedules; manual clock changes can affect timing. No API to lock the clock.
- Real "strict mode" = friction: Screen Time passcode (the strongest lock), mandatory cooldown before ending/deleting a rule, `denyAppRemoval`. Friction, not a guarantee.

## App selection privacy

- `FamilyActivityPicker` returns only **opaque tokens** (`FamilyActivitySelection`). No installed-apps list, no bundle IDs, no custom-styled picker.
- Main app can render a token's name+icon only via SwiftUI `Label(token)` (FamilyControls) — **but the lib ships no such component**, so out-of-the-box the RN main app shows a user-typed name + count. Reopening the picker shows current apps checked (with real names/icons) — that's where users review a preset's apps.
- **Tokens can change across OS updates** (e.g. iOS 17.5.1) and between picker and extension — don't treat as stable long-term IDs; matching can break.

## Testing

- Screen Time behaviors (picker, applying shields, shield appearance) work **only on a physical device**, not the simulator. Your React UI (lists, navigation, state) develops normally, incl. simulator. Keep a physical iPhone on the dev client with Fast Refresh.
