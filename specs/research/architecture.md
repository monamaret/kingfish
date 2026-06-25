# Architecture: `kingfish`

**Status:** Reflects the design settled in `001`–`005`; no implementation
exists yet. Update this doc with any resulting diagram/call-flow changes
*before* implementation starts on a new feature (per the constitution's
"Decision Recording & Research Workflow").

## What `kingfish` is

The single TUI front door into one developer's personal platform of
independently-deployed apps. Scaffolded once by `skipper`'s
`skipper tui new <repo-name>`; developed entirely in this repo afterward.
See [005-tui-shell-repo-boundary-and-naming.md](005-tui-shell-repo-boundary-and-naming.md)
for the repo-boundary decision this diagram reflects.

## Component overview

```
                         ┌─────────────────────────────────────────┐
                         │              kingfish (this repo)        │
                         │                                           │
  owner's terminal  ───▶ │  Launcher (built-ins + catalog entries)   │
                         │      │                                    │
                         │      ▼                                    │
                         │  Dispatch core (shared suspend-and-exec)  │
                         │   ├─ SSH-passthrough ──▶ Wishlist gateway │──▶ Soft Serve / future
                         │   │                                       │    Wish-pattern apps (GKE)
                         │   ├─ in-process embedded-view              │
                         │   │    ├─ Markdown reader (built-in)       │
                         │   │    ├─ stash adapter ──▶ pocket client  │──▶ pocket (separate repo)
                         │   │    └─ chat adapter  ──▶ rebus client   │──▶ rebus (separate repo)
                         │   └─ CLI-exec ──▶ local skipper-built CLI  │──▶ e.g. dashboard binary
                         │                                           │
                         │  App-catalog client (read-only, cached)   │◀── catalog doc (GCS/Firestore,
                         │  Lip Gloss theme system + notifications   │    written by skipper's admin
                         └─────────────────────────────────────────┘    command)
```

`kingfish` never writes to the catalog and holds no backend/deployment
infrastructure — that's `skipper`'s repo. `pocket` and `rebus` are
separate repos; `kingfish` only imports their published Go client
packages.

## Dispatch mechanisms

Three mechanisms, two of which share one driver core (per
[002-tui-shell-dispatch-and-catalog.md](002-tui-shell-dispatch-and-catalog.md)):

| Mechanism | Driver | Target | Theme propagation |
| --- | --- | --- | --- |
| SSH-passthrough | shared suspend-and-exec core, SSH command-builder | Wishlist gateway → a specific Wish-pattern app (`target` field) | Not applicable for v1 — off-the-shelf apps render entirely server-side |
| In-process embedded-view | compile-time `ViewFactory` registry | a built-in or an owner-side adapter, in the same binary | Reads the shared theme config directly (in-process) |
| CLI-exec | shared suspend-and-exec core, local-binary command-builder | a `skipper`-built local CLI binary | Free — both processes read the same local theme config file |

## App catalog

Source of truth is a durable static artifact (GCS/Firestore), written
only by `skipper`'s admin command. `kingfish`'s client mirrors
`rook-cli`'s cache-with-fallback: render from the last-fetched local
copy, refresh on launch plus a manual command, degrade gracefully if the
source is unreachable. Five flat interface types:
`ssh-passthrough`/`embedded-view`/`cli-exec`/`web`/`none`. See
[001-hybrid-tui-layer.md](001-hybrid-tui-layer.md) and
[002-tui-shell-dispatch-and-catalog.md](002-tui-shell-dispatch-and-catalog.md).

## Notification flow

```
embedded view (in-process)         out-of-process backend (e.g. rebus)
       │ tea.Cmd                            │
       ▼                                    ▼
shell.NotificationMsg ──────▶ root model's notification queue
                                      │
                                      ▼ (flushed only once the shell
                              status bar render          regains the terminal)
```

See [003-shell-notification-and-sync-freshness-model.md](003-shell-notification-and-sync-freshness-model.md)
and [004-notification-and-theming-customization.md](004-notification-and-theming-customization.md)
for the message shape and icon-theming resolution order.

## Internal References

- [001-hybrid-tui-layer.md](001-hybrid-tui-layer.md)
- [002-tui-shell-dispatch-and-catalog.md](002-tui-shell-dispatch-and-catalog.md)
- [003-shell-notification-and-sync-freshness-model.md](003-shell-notification-and-sync-freshness-model.md)
- [004-notification-and-theming-customization.md](004-notification-and-theming-customization.md)
- [005-tui-shell-repo-boundary-and-naming.md](005-tui-shell-repo-boundary-and-naming.md)
- [roadmap.md](roadmap.md)
- [.specify/memory/constitution.md](../../.specify/memory/constitution.md)
