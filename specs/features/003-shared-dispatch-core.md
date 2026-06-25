# Feature: Shared suspend-and-exec dispatch core

**Status:** Not started

## Source

- [`002-tui-shell-dispatch-and-catalog.md`](../research/002-tui-shell-dispatch-and-catalog.md) → Decision Log, 2026-06-24: "SSH-passthrough and CLI-exec share one underlying 'suspend-and-exec external process' driver core... with two thin command-builders... rather than two separate driver implementations."
- [`002-tui-shell-dispatch-and-catalog.md`](../research/002-tui-shell-dispatch-and-catalog.md) → Decision Log, 2026-06-24: "`github.com/charmbracelet/wishlist` is the shared network-multiplexing layer for Wish-pattern SSH apps... one Wishlist instance behind one GKE `LoadBalancer` Service, not one LoadBalancer per app."
- [`002-tui-shell-dispatch-and-catalog.md`](../research/002-tui-shell-dispatch-and-catalog.md) → Decision Log, 2026-06-24: "SSH-passthrough stays in v1, even though chat's supersession (`006`) leaves Soft Serve as its only v1 justification."
- [`001-hybrid-tui-layer.md`](../research/001-hybrid-tui-layer.md) → Decision Log, 2026-06-24: "Category 4 (TUI-only Kubernetes apps) uses one SSH-served binary per app (bbb-le/Soft Serve pattern); no separate Wishlist-style gateway is built." *(amended by the entry above to clarify Wishlist is used for network multiplexing, not app discovery.)*

## Scope

- [ ] One shared "suspend terminal control → exec external process → wait → restore" driver core
- [ ] SSH-passthrough command-builder: constructs an `ssh` invocation routed through the shared Wishlist gateway, including the catalog's `target` field for non-interactive addressing
- [ ] CLI-exec command-builder: constructs a local `skipper`-built binary invocation
- [ ] In-process embedded-view driver: dispatches against the compile-time `ViewFactory` registry (shared with item 001's built-in registry)

## Acceptance Criteria

- **AC-1**: Given an `ssh-passthrough` catalog entry, dispatch suspends the shell's terminal, execs `ssh` against the Wishlist gateway with the entry's `target` argument, and restores the shell on session end.
- **AC-2**: Given a `cli-exec` catalog entry, dispatch suspends the shell's terminal, execs the entry's `binaryPath`, and restores the shell on process exit.
- **AC-3**: Given an `embedded-view` catalog entry or a built-in `viewID`, dispatch resolves it against the compile-time `ViewFactory` registry with no subprocess suspend/restore involved.
- **AC-4**: A single shared driver implementation backs AC-1 and AC-2 — there is no second, independent suspend/restore/signal-handling code path.

## Constitution Compliance

| Principle | Status | Note |
| --- | --- | --- |
| I. Single-Owner, Minimal-Dependency Bias | PASS | One driver core instead of two avoids duplicated suspend/restore/signal-handling logic. |
| II. Compile-Time-Only Extensibility | PASS | The in-process embedded-view driver resolves only against the compile-time registry — no dynamic loading introduced by this item. |
| III. Catalog-Driven Discovery | N/A | This item consumes catalog entries (item 002's output); it doesn't fetch or cache them itself. |
| IV. Unified Dispatch Core / Catalog Schema | PASS | This item *is* Principle IV's "unified dispatch core" requirement, directly. |
| V. Glow-Derived UX Convention | N/A | Dispatch mechanics, not per-screen UX. |
| VI. Repo Boundary | PASS | All three drivers and the Wishlist client-side invocation live in this repo; Wishlist itself and any SSH-served app (e.g. Soft Serve) are external, never vendored. |
| VII. Secure-by-Default, Least Privilege | PASS | SSH-passthrough relies on the owner's existing SSH public-key auth; no new credential type is introduced by the dispatch core itself. |
| VIII. Test-First Development | PASS | The shared driver's suspend/exec/restore sequence and both command-builders are unit-testable against a fake subprocess. |

## Dependencies

- Item 002 (App-catalog client) — supplies the catalog entries this item dispatches.
