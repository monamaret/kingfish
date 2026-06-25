# Feature: Cross-app notification model

**Status:** Not started

## Source

- [`003-shell-notification-and-sync-freshness-model.md`](../research/003-shell-notification-and-sync-freshness-model.md) → Decision Log, 2026-06-24: "No real-time out-of-band signal (e.g. an OS-level desktop notification) during SSH-passthrough/CLI-exec sessions — notifications queue and flush to the status bar only once the shell regains the terminal."
- [`003-shell-notification-and-sync-freshness-model.md`](../research/003-shell-notification-and-sync-freshness-model.md) → Decision Log, 2026-06-24: "The platform-wide manual-only sync default is unchanged; the shell instead exposes a per-view, opt-in `RefreshOnReentry` config flag (default `false`) that lets an individual embedded view trigger one sync call when the owner navigates back into it."

## Scope

- [ ] A shared `shell.NotificationMsg{Source, Text, Level, Timestamp}` type, delivered via Bubble Tea's `Program.Send`
- [ ] A background, non-suspended goroutine path so out-of-process backends (e.g. a future `rebus` chat backend) can still deliver notifications during a suspended SSH-passthrough/CLI-exec session
- [ ] Queue-and-flush-on-return: notifications queue while the shell isn't rendering and flush to the status bar the moment it regains the terminal — no real-time interrupt
- [ ] Per-view, opt-in `RefreshOnReentry bool` field (default `false`) on the `ViewFactory`/catalog-entry registration struct

## Acceptance Criteria

- **AC-1**: Given a notification arrives while the shell is suspended (SSH-passthrough or CLI-exec), it is queued, not dropped, and rendered in the status bar immediately once the shell regains the terminal.
- **AC-2**: Given an embedded view with `RefreshOnReentry: true`, navigating back into that view triggers exactly one sync call — the same call the manual refresh keybinding already triggers, not a new mechanism.
- **AC-3**: Given an embedded view that does not set `RefreshOnReentry` (or sets it `false`), navigating into it triggers no automatic sync — behavior is unchanged from the manual-only default.

## Constitution Compliance

| Principle | Status | Note |
| --- | --- | --- |
| I. Single-Owner, Minimal-Dependency Bias | PASS | Uses Bubble Tea's own documented `Program.Send`/`ExecProcess` behavior rather than adding a new notification library or OS-level dependency. |
| II. Compile-Time-Only Extensibility | N/A | Message delivery mechanism, not view registration. |
| III. Catalog-Driven Discovery | N/A | Not catalog-related. |
| IV. Unified Dispatch Core / Catalog Schema | PASS (related) | `RefreshOnReentry` extends the same `ViewFactory`/catalog-entry registration struct Principle IV already governs — no new registration mechanism. |
| V. Glow-Derived UX Convention | PASS (related) | The status bar that renders notifications is the same persistent status bar Principle V already requires every screen to show. |
| VI. Repo Boundary | PASS | The notification type and queue live in this repo's root model; any backend (e.g. future `rebus`) is the notification *source*, never the queue owner. |
| VII. Secure-by-Default, Least Privilege | PASS | Notification text is already locally-known/non-sensitive at the shell layer; no new credential or network exposure. |
| VIII. Test-First Development | PASS | Queue-and-flush ordering and the `RefreshOnReentry` trigger are both unit-testable without a real backend connection. |

## Dependencies

- Item 004 (Theme system and UX convention) — the status bar this item renders into is defined there.
