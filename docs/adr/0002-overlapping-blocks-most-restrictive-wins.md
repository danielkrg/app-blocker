# 2. Overlapping blocks resolve by "most-restrictive wins"

Date: 2026-12-03

## Status

Accepted

## Context

The app allows multiple [[block]]s to run at once, each started from its own [[preset]]. Because the same app can appear in more than one preset, an app can end up covered by two active blocks at the same time with different end moments ([[overlap]]).

The operating system shows the [[shield]] *per app* and can display that app's own end time, which is what makes concurrent blocks workable. But matching an opened app back to *which* block it belongs to is, by the Screen Time library's own admission, best-effort and not guaranteed — it becomes ambiguous precisely when blocks overlap. We needed one unambiguous rule for "how long is this app actually blocked?"

Options considered:
- **Forbid overlap** — reject starting a block containing an app already in an active block. Unambiguous, but inflexible and surprising for the user ("why can't I add this?").
- **Earliest end wins** — weakens a block the user set; violates the product's strictness intent.
- **Latest end wins (chosen)** — the app is blocked until the last covering block ends.

## Decision

Allow overlap. An app covered by multiple active blocks is blocked until the **latest** end moment among them (most-restrictive wins). The app is the single source of truth for this effective end time. In the UI, a preset that shares apps with another active block shows a count-only flag ("shares N apps with another active block"); it cannot name the shared apps because the OS hides app identities from the main app.

## Consequences

- The in-app effective end-time per app is reliable (the app computes it from its own records).
- The **shield's displayed time under overlap** depends on the OS's best-effort token→block matching, so it may occasionally show a different covering block's time than the latest. This is a known risk to validate on a physical device during the first spike; the block itself still correctly lasts until the latest end.
- Consistent with "a running block can only get stricter": the most-restrictive rule never shortens anyone's block.
- No app is ever silently unblocked early because another block's timer ran out first.
