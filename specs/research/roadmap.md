# Roadmap: `kingfish` implementation plan

**Status:** All five research docs (001–005) are complete — the shell's
design (interaction-model mapping, dispatch taxonomy, catalog schema,
notification/theming model, repo boundary) is settled. No feature items
exist yet under `specs/features/`; no implementation code exists yet.

This roadmap is the single, current view of "what's next" and "where we
are" for `kingfish`. Each section below corresponds to a feature item
under `specs/features/`, in dependency order, and is only added once the
research behind it has actually settled a buildable shape — nothing here
should be speculative scope.

## 0. Outstanding design questions

The single tracked location for open research/design items surfaced
during research but deliberately left open rather than guessed at.

- [ ] Exact shape of the optional category-3 (GitHub/dev-toolchain
  integration) cross-repo aggregator — deferred escalation, only scoped
  if/when a real cross-repo need shows up. See
  [001-hybrid-tui-layer.md → Open Questions](001-hybrid-tui-layer.md#open-questions) — owner: mona.
- [ ] Exact shared "cached remote lookup" helper design (reused by the
  catalog client and any future GitHub-API client). Implementation
  detail, not a research blocker. See
  [001-hybrid-tui-layer.md → Open Questions](001-hybrid-tui-layer.md#open-questions) — owner: mona.
- [ ] Whether `skipper tui new`'s scaffold template is generated from an
  embedded Go template set or a separate template repo it clones — an
  implementation choice for whoever builds that `skipper`-side command,
  not a `kingfish`-side decision. See
  [005-tui-shell-repo-boundary-and-naming.md → Open Questions](005-tui-shell-repo-boundary-and-naming.md#open-questions).

## 1. First release — the shell itself

Feature items now exist under `specs/features/` for every capability below
(see `specs/001-research-feature-list/` for how they were derived). In
dependency order, once
`skipper tui new` has scaffolded this repo's starting structure (Go
module, Bubble Tea/Lip Gloss/Wish dependency set, empty `ViewFactory`
registry, catalog-client stub, theme-loading scaffold — see
[005-tui-shell-repo-boundary-and-naming.md](005-tui-shell-repo-boundary-and-naming.md)),
the expected feature sequence is:

- [ ] **Launcher and built-in app registry** — the unified, flat list of
  built-ins (the Markdown reader) and catalog-driven entries, built-ins
  first; reserved-`viewID` collision handling. See
  [002-tui-shell-dispatch-and-catalog.md](002-tui-shell-dispatch-and-catalog.md)
  and [specs/features/001-launcher-and-builtin-registry.md](../features/001-launcher-and-builtin-registry.md).
- [ ] **App-catalog client** — fetch + `rook-cli`-style local
  cache-with-fallback, launch-only refresh plus a manual refresh
  command/keybinding. See
  [001-hybrid-tui-layer.md](001-hybrid-tui-layer.md),
  [002-tui-shell-dispatch-and-catalog.md](002-tui-shell-dispatch-and-catalog.md),
  and [specs/features/002-app-catalog-client.md](../features/002-app-catalog-client.md).
- [ ] **Shared suspend-and-exec dispatch core**, with SSH-passthrough
  (via a shared Wishlist gateway) and CLI-exec as its two thin
  command-builders, plus the in-process embedded-view driver (compile-time
  `ViewFactory` registry). See
  [002-tui-shell-dispatch-and-catalog.md](002-tui-shell-dispatch-and-catalog.md)
  and [specs/features/003-shared-dispatch-core.md](../features/003-shared-dispatch-core.md).
- [ ] **Lip Gloss theme system and Glow-derived UX convention** —
  `Esc`/`q` back, `?` help drawer, persistent status bar; theme
  propagation split by dispatch mechanism. See
  [002-tui-shell-dispatch-and-catalog.md](002-tui-shell-dispatch-and-catalog.md)
  and [specs/features/004-theme-system-and-ux-convention.md](../features/004-theme-system-and-ux-convention.md).
- [ ] **Cross-app notification model** — `shell.NotificationMsg`
  delivered via `tea.Program.Send`, queue-and-flush-on-return, the
  per-view opt-in `RefreshOnReentry` flag. See
  [003-shell-notification-and-sync-freshness-model.md](003-shell-notification-and-sync-freshness-model.md)
  and [specs/features/005-cross-app-notification-model.md](../features/005-cross-app-notification-model.md).
- [ ] **Notification icon/emoji theming** — the `notifications` theme-file
  section and `usernameInitialEmoji` resolution order. See
  [004-notification-and-theming-customization.md](004-notification-and-theming-customization.md)
  and [specs/features/006-notification-icon-theming.md](../features/006-notification-icon-theming.md).
- [ ] **Soft Serve as the v1 SSH-passthrough test case**, behind the
  shared Wishlist gateway — proves category 4 (TUI-only Kubernetes apps)
  end to end before any `skipper`-built Wish-pattern app exists. See
  [001-hybrid-tui-layer.md](001-hybrid-tui-layer.md),
  [002-tui-shell-dispatch-and-catalog.md](002-tui-shell-dispatch-and-catalog.md),
  and [specs/features/007-soft-serve-ssh-passthrough.md](../features/007-soft-serve-ssh-passthrough.md).

## 2. Later — owner-side embedded-view adapters

Deferred until their respective backends exist (tracked in `skipper`'s
own roadmap, not duplicated here):

- [ ] Stash embedded view, importing `pocket`'s public client package,
  once `pocket` exists.
- [ ] Chat embedded view, importing `rebus`'s public client package,
  once `rebus` exists — TUI-only for v1 (its web client was deferred at
  the platform level).

## Internal References

- [001-hybrid-tui-layer.md](001-hybrid-tui-layer.md)
- [002-tui-shell-dispatch-and-catalog.md](002-tui-shell-dispatch-and-catalog.md)
- [003-shell-notification-and-sync-freshness-model.md](003-shell-notification-and-sync-freshness-model.md)
- [004-notification-and-theming-customization.md](004-notification-and-theming-customization.md)
- [005-tui-shell-repo-boundary-and-naming.md](005-tui-shell-repo-boundary-and-naming.md)
- [.specify/memory/constitution.md](../../.specify/memory/constitution.md)
