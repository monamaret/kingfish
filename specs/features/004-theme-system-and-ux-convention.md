# Feature: Lip Gloss theme system and Glow-derived UX convention

**Status:** Not started

## Source

- [`002-tui-shell-dispatch-and-catalog.md`](../research/002-tui-shell-dispatch-and-catalog.md) → Decision Log, 2026-06-24: "Multi-screen apps: a plugged-in embedded-view app can own a full nested screen stack... the shell shares only a thin global UX convention, directly adopted from Glow's real, proven design: `Esc`/`q` steps back one level..., `?` toggles a help-overlay 'drawer'..., and a persistent one-line status bar..."
- [`002-tui-shell-dispatch-and-catalog.md`](../research/002-tui-shell-dispatch-and-catalog.md) → Decision Log, 2026-06-24: "Theme propagation splits by dispatch mechanism, not a single yes/no: CLI-exec gets theme consistency for free... SSH-passthrough theme propagation does not apply for v1 (off-the-shelf apps like Soft Serve render entirely server-side with their own baked-in styling)."

## Scope

- [ ] Lip Gloss-based theme config file, read by every in-process embedded view and by CLI-exec'd `skipper`-built binaries
- [ ] Shared global UX convention applied by every embedded view: `Esc`/`q` back, `?` help-overlay drawer, persistent one-line status bar
- [ ] No shared screen-stack management library — each multi-screen app owns its own internal Bubble Tea sub-model/state machine
- [ ] No theme propagation attempted for SSH-passthrough targets (explicitly out of scope for v1)

## Acceptance Criteria

- **AC-1**: Given any in-process embedded view, pressing `Esc` or `q` steps back one navigation level, eventually returning to the launcher at the view's top level.
- **AC-2**: Given any in-process embedded view, pressing `?` toggles a two-column help-overlay drawer listing that screen's keybindings.
- **AC-3**: Given a CLI-exec'd binary, it reads the same local theme config file the shell itself reads, with no explicit propagation step required.
- **AC-4**: Given an SSH-passthrough session (e.g. Soft Serve), the shell makes no attempt to communicate theme config to the remote/server-rendered process.

## Constitution Compliance

| Principle | Status | Note |
| --- | --- | --- |
| I. Single-Owner, Minimal-Dependency Bias | PASS | No shared screen-stack library is built for two cases (chat, stash) absent a demonstrated need beyond them. |
| II. Compile-Time-Only Extensibility | N/A | UX/theme convention, not view registration. |
| III. Catalog-Driven Discovery | N/A | Not catalog-related. |
| IV. Unified Dispatch Core / Catalog Schema | N/A | Not a dispatch-mechanism change. |
| V. Glow-Derived UX Convention | PASS | This item *is* Principle V's direct implementation. |
| VI. Repo Boundary | PASS | Theme config and UX convention code live in this repo; SSH-passthrough targets' own rendering is explicitly untouched, per the repo boundary. |
| VII. Secure-by-Default, Least Privilege | N/A | No credential surface. |
| VIII. Test-First Development | PASS | Navigation/help-drawer behavior and the CLI-exec shared-config read path are both unit-testable independent of any specific embedded view's content. |

## Dependencies

- None directly, though every embedded view (items 001, 005, 006, and future stash/chat adapters) depends on this item's convention being defined first.
