# Feature: Soft Serve as the v1 SSH-passthrough test case

**Status:** Not started

## Source

- [`001-hybrid-tui-layer.md`](../research/001-hybrid-tui-layer.md) → Decision Log, 2026-06-24: "Category 4 (TUI-only Kubernetes apps) uses one SSH-served binary per app (bbb-le/Soft Serve pattern), with the app catalog (not a live gateway) supplying the connect address."
- [`002-tui-shell-dispatch-and-catalog.md`](../research/002-tui-shell-dispatch-and-catalog.md) → Decision Log, 2026-06-24: "SSH-passthrough stays in v1, even though chat's supersession (`006`) leaves Soft Serve as its only v1 justification... category 4... is one of the platform's four original TUI usage categories, independent of chat's design history; Soft Serve is a deliberate proof of a real, generically-needed future capability."

## Scope

- [ ] A catalog entry for `github.com/charmbracelet/soft-serve` (interface type `ssh-passthrough`, with `host`/`port` pointing at the shared Wishlist gateway and a `target` identifying the Soft Serve backend)
- [ ] End-to-end verification that selecting this entry from the launcher suspends the shell, execs `ssh` against Wishlist with the `target` argument, and hands the full session to Soft Serve
- [ ] Confirmation that no theme propagation is attempted toward Soft Serve (per item 004's explicit SSH-passthrough exclusion)

## Acceptance Criteria

- **AC-1**: Given Soft Serve is deployed and reachable via the shared Wishlist gateway, selecting its catalog entry in the launcher hands the owner a working Soft Serve SSH session with no intermediate picker (the catalog's `target` field avoids Wishlist's own redundant menu).
- **AC-2**: Given the SSH session ends (the owner exits Soft Serve), the shell terminal is restored and the launcher is shown again.
- **AC-3**: This is the only v1 consumer of the `ssh-passthrough` dispatch mechanism — no second SSH-passthrough app is required to ship alongside it.

## Constitution Compliance

| Principle | Status | Note |
| --- | --- | --- |
| I. Single-Owner, Minimal-Dependency Bias | PASS | Soft Serve is referenced, not forked or vendored — it's an independently-deployed app reached purely through the catalog + dispatch core. |
| II. Compile-Time-Only Extensibility | N/A | SSH-passthrough has no `ViewFactory` registration — Soft Serve renders entirely server-side. |
| III. Catalog-Driven Discovery | PASS (related) | Exercises item 002's catalog client against a real `ssh-passthrough` entry, including the `target` field's non-interactive addressing. |
| IV. Unified Dispatch Core / Catalog Schema | PASS | Directly exercises the `ssh-passthrough` schema type and the shared suspend-and-exec driver (item 003) end to end. |
| V. Glow-Derived UX Convention | N/A (explicit exclusion) | Soft Serve renders with its own baked-in styling, per item 004's decision that SSH-passthrough theme propagation doesn't apply for v1. |
| VI. Repo Boundary | PASS | This repo holds only the catalog entry and dispatch code reaching Soft Serve — Soft Serve's own deployment/manifests live in `skipper`'s repo (`deployments/`), never here. |
| VII. Secure-by-Default, Least Privilege | PASS | Auth is the owner's existing SSH public key, unchanged by this item. |
| VIII. Test-First Development | PASS | The catalog-entry-to-`ssh`-invocation mapping is unit-testable; full end-to-end session handoff is the one piece needing an actual Soft Serve deployment to verify. |

## Dependencies

- Item 002 (App-catalog client) — supplies the `ssh-passthrough` catalog entry.
- Item 003 (Shared dispatch core) — provides the SSH-passthrough driver this item exercises.
