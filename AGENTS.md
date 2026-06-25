# Agent Guide

Auto-loaded by opencode as project-level instructions (see `opencode.json`
-> `instructions`, if present). Extend this file as the project evolves —
especially once `kingfish`'s Go module exists and there are real build/
test/lint commands to record.

## Project

`kingfish` is a private TUI shell — the single front door into one
developer's personal platform of independently-deployed apps. It is
scaffolded once by `skipper`'s `skipper tui new <repo-name>` generator
command and then developed entirely in this repo; `skipper` has no
ongoing lifecycle role over it beyond the app-catalog document it writes
and `kingfish` reads (see
[specs/research/005-tui-shell-repo-boundary-and-naming.md](specs/research/005-tui-shell-repo-boundary-and-naming.md)).

`kingfish` hosts:

- **The launcher** — a unified, flat list of built-in apps (compiled into
  the binary, e.g. a Markdown reader) and dynamic, catalog-driven apps,
  built-ins listed first.
- **The app-catalog client** — fetches a durable catalog document
  (Cloud Storage/Firestore, written by `skipper`'s admin command),
  caches it locally with `rook-cli`-style fallback, and refreshes on
  launch plus a manual refresh command — no background polling.
- **Three dispatch mechanisms**, sharing one "suspend-and-exec" driver
  core where applicable: **SSH-passthrough** (via a shared
  `github.com/charmbracelet/wishlist` gateway — one instance, one GKE
  `LoadBalancer`, for every Wish-pattern SSH app), **in-process
  embedded-view** (a compile-time `ViewFactory` registry, no dynamic
  plugin loading), and **CLI-exec** (shelling out to a local
  `skipper`-built binary, e.g. a deployment dashboard CLI).
- **The owner's compiled-in embedded-view adapters** for independently
  deployed apps — importing their published, non-`internal/` Go client
  packages (e.g. `pocket`'s stash client, `rebus`'s chat client). These
  adapters live here, not in `skipper`'s or the adapted app's own repo,
  because `kingfish`'s dispatch resolves `viewID`s against a compile-time
  registry with no dynamic loading — the adapter must be compiled into
  this same binary.
- **The Lip Gloss theme system** and the **Glow-derived UX convention**
  (`Esc`/`q` back, `?` help drawer, persistent status bar) every embedded
  view follows.
- **The cross-app notification model** — a shared `shell.NotificationMsg`
  type, delivered via Bubble Tea's `Program.Send`, queued and flushed to
  the status bar only once the shell regains the terminal (no real-time
  interrupt during a suspended SSH-passthrough/CLI-exec session), with a
  light, config-driven icon/emoji theming layer (per-app, per-type, plus
  a username-initial-emoji substitution for chat).

`kingfish` does **not** hold any backend/deployment infrastructure, the
source of any independently-deployed app it adapts, or a fork/vendor of
any reference pattern it draws on (`bbb-le`, `rook-reference`, `sight`,
`glow`, `wishlist` — referenced, never forked). This is a private,
non-public repo, not designed for reuse outside this context. See
[.specify/memory/constitution.md](.specify/memory/constitution.md) for the
non-negotiable principles governing the project.

## Conventions

- **Language/stack:** The `kingfish` binary MUST be written in Go — no
  other implementation language is in scope for the binary itself. Bubble
  Tea (TUI framework), Lip Gloss (styling), Wish (SSH server framework,
  for any future SSH-served piece), Wishlist (shared SSH
  network-multiplexing gateway for Wish-pattern apps this shell
  dispatches to). Standard Go project layout, wrapped errors
  (`fmt.Errorf("...: %w", err)`), structured logging, `context.Context`
  propagation. (Final dependency-management/CLI-framework choices are
  recorded here once decided.)
- **`kingfish` is a local client binary, not a deployed service.** It is
  installed and run on the owner's own machine — there is no container
  image, Kubernetes manifest, or other deployment artifact for `kingfish`
  itself. (This is unrelated to the SSH-served *apps* it dispatches to,
  e.g. Soft Serve, which run on GKE independently of `kingfish`.)
- **No time estimates.** Never specify, guess, assume, or recommend how
  much human time a task, feature, or piece of work will take to
  complete — not in research docs, feature items, plans, tasks, roadmap
  entries, release notes, or conversation. Scope, sequencing, and
  dependency order are fine to state; calendar/effort estimates are not.
- **Extensibility is compile-time only.** Every embedded view —
  built-in or adapter — registers against a `ViewFactory` resolved at
  compile time. No dynamic plugin loading, no runtime code loading. A
  `viewID` collision between a catalog entry and a reserved built-in is a
  configuration error (reject/log), never a silent override.
- **Catalog client is read-only here.** `kingfish` never writes to the
  app catalog — that's `skipper`'s admin command. The client mirrors
  `rook-cli`'s cache-with-fallback pattern: render from the last-fetched
  local copy, refresh on launch and via a manual command, degrade
  gracefully (stale-but-usable) on a catalog-source outage.
- **One shared dispatch driver core.** SSH-passthrough and CLI-exec are
  both "suspend the shell's terminal control, exec an external process,
  wait, restore" — implemented once, with two thin command-builders, not
  two separate driver implementations.
- **UX convention is shared; screen-stack code is not.** Every embedded
  view follows the Glow-derived convention (`Esc`/`q`, `?`, status bar);
  multi-screen apps own their own internal Bubble Tea sub-model/state
  machine — `kingfish` does not impose a shared stack-management library.
- **No long-lived credentials.** SSH-public-key auth for TUI/SSH access;
  WebAuthn/passkeys (not the SSH key directly) for any embedded adapter's
  web-facing backend; no static keys or service-account credentials
  anywhere in this repo.
- **Test-driven development (NON-NEGOTIABLE):** write a failing test
  before writing the implementation that makes it pass — red-green-
  refactor, for every dispatch driver, the catalog client, the
  notification queue, and every embedded-view adapter.
- **No speculative abstraction:** this is a single-owner, private shell —
  don't generalize for hypothetical multi-tenant, pluggable, or
  open-source use.

## Build / Test / Lint

Not yet established — `kingfish`'s Go module does not exist yet. Once it
does, record the real commands here (e.g. `go build ./...`, `go test
./...`, a `./scripts/check.sh` for `gofmt`/`go vet`/`staticcheck`). No
change lands without these commands passing, per the test-driven
development convention above.

## Subagents

None yet. Add entries here, one line per agent, as project-scoped
subagents are created.

## Skills

Beyond the Spec Kit-generated `.claude/skills/speckit-*/` command surface:

- **`tech-research`** — research a technical question/library choice/
  architecture decision following the standardized `specs/research/`
  pattern (library/best-fit assessment, existing-implementation survey,
  mandatory Web Citations section). Use before a topic becomes a feature
  item.
- **`release-tracking`** — gates implementation work on it tracing to an
  existing `specs/features/` item, roadmap entry, or issue; generates the
  release directory and a standardized `CHANGELOG.md` entry (from
  `specs/releases/CHANGELOG-TEMPLATE.md`) when a release closes.

Add entries here, one per skill, as more project-specific skills are
created.

## Feature development process

The fixed pipeline from idea to shipped capability — steps are not
skipped, reordered, or collapsed, even for small features:

1. **Numbered research discussion document** — open or extend a numbered
   doc under `specs/research/` (copy `specs/research/research-template.md`
   for a new one) and record confirmed decisions in its Decision Log
   (date, decision, rationale, owner; superseded entries are kept, marked
   **Superseded**, not deleted).
2. **Feature item creation** — create a feature item under
   `specs/features/` from `specs/features/TEMPLATE.md`, pointing back to
   the now-confirmed decisions rather than re-deciding anything inline.
3. **Roadmap inclusion** — add the feature item to
   [specs/research/roadmap.md](specs/research/roadmap.md) in its
   dependency-ordered place, keeping the roadmap the single current view
   of "what's next."
4. **Architecture sync** — update
   [specs/research/architecture.md](specs/research/architecture.md) with
   any resulting diagram/call-flow changes *before* implementation starts.
5. **Spec Kit workflow** — only then run the Spec Kit (speckit) workflow
   (`/speckit.specify` → `/speckit.clarify` → `/speckit.plan` →
   `/speckit.tasks` → `/speckit.implement`, etc.) to produce spec/plan/
   tasks artifacts and drive implementation, following the documented
   process at https://github.com/github/spec-kit/blob/main/spec-driven.md
   rather than improvising a different artifact shape.

## Release process

Each release is packaged as a directory `specs/releases/X.XX-name/` once
its features have actually shipped — not drafted ahead of the work it
documents. It MUST contain:

- **Final feature list** — the definitive shipped-feature list, each
  entry linking back to its `specs/features/` item (and from there to the
  research doc/Decision Log entries that justified it).
- **Release notes** — a plain, owner-facing summary of what changed and
  why (no external-user/marketing framing — this is a private,
  single-owner project).
- **Unit and integration tests** — both layers, covering the release's
  capabilities end to end; a release isn't "final" until both exist and
  pass.
- **Usage guide** — how to install, configure, and run `kingfish` with
  that release's capabilities.

Every release also adds an entry to the root `CHANGELOG.md`, using the
scaffold in `specs/releases/CHANGELOG-TEMPLATE.md` (one line item per
shipped capability, linked back to its `specs/features/` item; a
**Deferred** category for anything pushed out of scope). The
`release-tracking` skill (see "Skills" above) automates both this step
and the scope-alignment check that should gate implementation work in the
first place.

### Build, artifacts, and tagging

- **GitHub's build-and-release pipeline is the only supported build/
  release path.** Artifact builds (the Go binary — there is no container
  image, since `kingfish` is a local client, not a deployed service) and
  the actual GitHub Release MUST be produced by a GitHub Actions workflow
  in this repo — never a manually-run local build pushed by hand as the
  release artifact.
- **Branch and release tagging are both required.** Feature work happens
  on a branch (the Spec Kit `NNN-feature-name` convention already in use
  — see `.specify/extensions/git/`); a shipped release gets an actual git
  tag (semantic versioning, `vX.Y.Z`) pointing at the commit the
  corresponding `specs/releases/X.XX-name/` directory documents, so the
  tag and the release directory always refer to the same shipped state.

## Notes

- **`README.md` (repo root) is the "must read" user documentation.**
  Treat it as the canonical entry point for anyone using `kingfish` (not
  contributing to it) — installation, configuration, and day-to-day usage
  belong there, kept current as real capabilities ship. `AGENTS.md`/
  `CLAUDE.md` are contributor/agent-facing; `README.md` is user-facing —
  don't let user-relevant instructions exist only in this file.
- Treat [.specify/memory/constitution.md](.specify/memory/constitution.md)
  as the source of truth for non-negotiable principles, and
  [specs/research/roadmap.md](specs/research/roadmap.md) for current task
  status once research/roadmap work begins.
- Reference implementations (consulted for design patterns, never forked
  or vendored): `github.com/monamaret/bbb-le` (SSH-session-served TUI —
  Bubble Tea, Wish, Cobra, GKE via Kustomize), `github.com/monamaret/rook-reference`
  and `github.com/monamaret/sight` (stateless TUI client + RPC/HTTPS
  server, SSH used only for the auth challenge), `github.com/charmbracelet/glow`
  (the UX convention `kingfish` adopts), `github.com/charmbracelet/wishlist`
  (the shared SSH network-multiplexing gateway), `github.com/charmbracelet/soft-serve`
  (the v1 SSH-passthrough test case).
- `skipper` (`github.com/monamaret/skipper`) owns the app-catalog *write*
  path and the backend/deployment infrastructure for every app `kingfish`
  dispatches to — `kingfish` only ever reads the catalog, never writes
  it, and holds no backend code itself.
- The owner's embedded-view adapters for `pocket` (Markdown stash) and
  `rebus` (private 1:1 chat) live in *this* repo once those backends
  exist, importing their published Go client packages — not in
  `skipper`'s repo and not in `pocket`'s/`rebus`'s own repos. See
  [specs/research/005-tui-shell-repo-boundary-and-naming.md → Decision Log](specs/research/005-tui-shell-repo-boundary-and-naming.md#decision-log).
- Out of scope for this project: dynamic/runtime plugin loading, a shared
  cross-app screen-stack library, productizing or open-sourcing
  `kingfish` for external users, and any backend/deployment
  infrastructure — don't suggest features that point in those directions.

<!-- SPECKIT START -->
For additional context about technologies to be used, project structure,
shell commands, and other important information, read the current plan
<!-- SPECKIT END -->
