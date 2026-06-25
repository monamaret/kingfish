# Feature: App-catalog client

**Status:** Not started

## Source

- [`001-hybrid-tui-layer.md`](../research/001-hybrid-tui-layer.md) → Decision Log, 2026-06-24: "`skipper`'s single TUI front door... discovers apps via an app catalog stored as a durable static artifact... Every client mirrors `rook-cli`'s local cache-with-fallback pattern... render from the last-fetched local copy, refresh opportunistically, and fall back to the cached copy if the catalog source is unreachable."
- [`002-tui-shell-dispatch-and-catalog.md`](../research/002-tui-shell-dispatch-and-catalog.md) → Decision Log, 2026-06-24: "Catalog interface schema confirmed: five types (`ssh-passthrough`, `embedded-view`, `cli-exec`, `web`, `none`), each with only its own relevant fields, flat per-type."
- [`002-tui-shell-dispatch-and-catalog.md`](../research/002-tui-shell-dispatch-and-catalog.md) → Decision Log, 2026-06-24: "Catalog refresh is launch-only, plus a manual refresh command/keybinding — no automatic background refresh while the launcher sits idle."

## Scope

- [ ] Catalog fetch from the durable static artifact (GCS/Firestore, written by `skipper`'s admin command) — read-only from this repo's side
- [ ] Local cache-with-fallback (`rook-cli`-style): render last-fetched copy, fall back transparently on a fetch failure
- [ ] Five-type flat schema parsing: `ssh-passthrough` (`host`, `port`, `target`), `embedded-view` (`viewID`), `cli-exec` (`binaryPath`), `web` (`url`), `none` (no fields, never written)
- [ ] Launch-only refresh, plus a manual refresh command/keybinding — no background polling timer

## Acceptance Criteria

- **AC-1**: Given the catalog source is unreachable on launch, the shell renders the last-successfully-fetched local copy instead of failing to start.
- **AC-2**: Given a catalog document with all five interface types present, the client parses each into its own typed entry with only its relevant fields populated.
- **AC-3**: Given the shell is idle with the launcher open, no catalog fetch occurs until the manual refresh command/keybinding is invoked.

## Constitution Compliance

| Principle | Status | Note |
| --- | --- | --- |
| I. Single-Owner, Minimal-Dependency Bias | PASS | Reuses an already-proven cache-with-fallback pattern (`rook-cli`) rather than inventing a new one. |
| II. Compile-Time-Only Extensibility | N/A | Catalog parsing, not view registration — `embedded-view` entries still resolve against the compile-time registry elsewhere (item 001/003). |
| III. Catalog-Driven Discovery | PASS | This item *is* Principle III's direct implementation — durable static artifact, cache-with-fallback, no bespoke registry service. |
| IV. Unified Dispatch Core / Catalog Schema | PASS | Implements the exact five-type flat schema Principle IV requires, no more, no fewer types. |
| V. Glow-Derived UX Convention | N/A | Catalog data layer, not a rendered screen. |
| VI. Repo Boundary | PASS | Client (read) only — the catalog *write* path stays in `skipper`'s repo, never duplicated here. |
| VII. Secure-by-Default, Least Privilege | PASS | Read credential for GCS/Firestore is the only credential this item touches; no long-lived key is held beyond what the read path requires. |
| VIII. Test-First Development | PASS | Cache-with-fallback behavior (stale-but-usable vs. fresh) is independently unit-testable against a mocked fetch failure. |

## Dependencies

- None — other dispatch-mechanism items (003) consume catalog entries this item produces, but this item itself has no upstream dependency within this feature set.
