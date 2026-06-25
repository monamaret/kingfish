# Feature: Notification icon/emoji theming

**Status:** Not started

## Source

- [`004-notification-and-theming-customization.md`](../research/004-notification-and-theming-customization.md) → Decision Log, 2026-06-24: "Notification icon theming is config-only (icon string + a `usernameInitialEmoji` character map), not a templating engine — extending `007`'s existing theme file with a new `notifications` section."
- [`004-notification-and-theming-customization.md`](../research/004-notification-and-theming-customization.md) → Decision Log, 2026-06-24: "`shell.NotificationMsg` (from `015`) gains two optional fields: `Type string` (app-defined subtype, separate from the existing `Level` severity) and `Fields map[string]string` (small app-supplied structured data, e.g. a sender's username)."
- [`004-notification-and-theming-customization.md`](../research/004-notification-and-theming-customization.md) → Decision Log, 2026-06-24: "Resolution order: app+type → app default → global default, with `usernameInitialEmoji` checked first when an app+type entry opts into it via `useUsernameInitial: true`. A missing/unconfigured entry at any level always falls back gracefully, never errors."

## Scope

- [ ] `Type string` and `Fields map[string]string` optional fields added to `shell.NotificationMsg` (item 005's type)
- [ ] A `notifications` section in the existing Lip Gloss theme file (item 004's config), keyed by app `Source` then notification `Type`
- [ ] `usernameInitialEmoji` character map, case-insensitive lookup on the first character of `Fields["username"]`
- [ ] Four-step resolution order: app+type's `useUsernameInitial` → app+type's `icon` → app's `default.icon` → global `default.icon`, with graceful fallback at every step

## Acceptance Criteria

- **AC-1**: Given a notification with `Source: "chat"`, `Type: "new-message"`, and `Fields["username"]` set, and the theme config has `useUsernameInitial: true` for that app+type, the rendered icon is the configured emoji for that username's first character.
- **AC-2**: Given a notification whose app+type has no `notifications` entry at all, the rendered icon falls back to the global `default.icon` with no error.
- **AC-3**: Given an unmapped username-initial character, resolution falls back to the app+type's own `icon` (or further down the chain) rather than erroring.

## Constitution Compliance

| Principle | Status | Note |
| --- | --- | --- |
| I. Single-Owner, Minimal-Dependency Bias | PASS | Explicit config fields chosen over a `text/template`-based engine — more power than a personal config file needs. |
| II. Compile-Time-Only Extensibility | N/A | Config-driven rendering, not view registration. |
| III. Catalog-Driven Discovery | N/A | Not catalog-related. |
| IV. Unified Dispatch Core / Catalog Schema | N/A | Not a dispatch-mechanism change. |
| V. Glow-Derived UX Convention | PASS (related) | Extends the same theme file Principle V's theme system already establishes — no second config surface. |
| VI. Repo Boundary | PASS | Entirely local, in-process rendering config — no backend/infra touched. |
| VII. Secure-by-Default, Least Privilege | PASS | `Fields` values (e.g. a username) are already visible to the owner via the notification's own `Text` — no new exposure. |
| VIII. Test-First Development | PASS | The four-step resolution order is fully unit-testable via table-driven tests over the config map, independent of any real notification source. |

## Dependencies

- Item 005 (Cross-app notification model) — extends `shell.NotificationMsg`, defined there.
- Item 004 (Theme system and UX convention) — extends the theme config file, defined there.
