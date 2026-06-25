<!--
Sync Impact Report
Version change: (none) → 1.0.0
Modified principles: none — initial ratification.
Added sections: all (Core Principles I–VIII, Security & Operational
  Posture, Decision Recording & Research Workflow, Release Process,
  Governance).
Templates requiring updates:
  - specs/research/research-template.md ✅ adapted (stack/security
    sections reference kingfish's actual constraints, not skipper's)
  - specs/releases/CHANGELOG-TEMPLATE.md ✅ adapted
Follow-up TODOs: none.
-->

# Kingfish Constitution

## Core Principles

### I. Single-Owner, Minimal-Dependency Bias (No Speculative Abstraction)
Every dependency, abstraction, configuration knob, or generalization MUST
justify itself against `kingfish`'s actual scope: a private, non-public
TUI shell built for one developer's own personal platform. It is not
distributed, packaged, or supported for external users. Features,
refactors, or designs that point toward productizing, open-sourcing, or
generalizing `kingfish` into a multi-tenant or pluggable framework MUST be
rejected outright — they are explicitly out of scope unless a future
decision deliberately changes this constitution.
**Rationale**: A private shell serving one owner's known, finite set of
apps has no need to carry the design weight of a general-purpose TUI
framework. Every abstraction added "just in case" is unjustified cost.

### II. Compile-Time-Only Extensibility — No Dynamic Plugin Loading
Every embedded view `kingfish` hosts — built-ins (e.g. the Markdown
reader) and the owner's adapters for independently-deployed apps (e.g.
`pocket`'s stash view, `rebus`'s chat view) alike — MUST be registered
against a `ViewFactory` resolved at compile time, never loaded dynamically
at runtime. A `viewID` collision between a catalog entry and a reserved
built-in `viewID` MUST be rejected/logged as a configuration error, never
silently resolved to one or the other.
**Rationale**: Compile-time-only registration is what makes `kingfish`'s
binary self-contained and its dispatch behavior fully predictable — it
also has the direct consequence that any app's embedded-view adapter must
be compiled into this same binary, which is *why* those adapters live in
this repo rather than in `skipper`'s or the adapted app's own repo (see
Principle VI).

### III. Catalog-Driven Discovery, Cache-with-Fallback
`kingfish`'s app catalog is sourced from a durable, static artifact (Cloud
Storage or Firestore, written by `skipper`'s admin command) — never a
bespoke always-on registry service. Every client mirrors a `rook-cli`-style
local cache-with-fallback: render from the last-successfully-fetched local
copy, refresh opportunistically (launch-only, plus a manual refresh
command/keybinding — no background polling timer), and fall back to the
cached copy transparently if the catalog source is unreachable. Adding or
removing an app is a catalog write plus deploying that app's own manifest
— it MUST NOT require redeploying or restarting `kingfish` itself.
**Rationale**: Removes the catalog source from the common-path critical
chain entirely — every app already known to the client stays fully
launchable even if the catalog backend is down, degrading gracefully
(stale-but-usable) rather than becoming "shell unusable."

### IV. Unified Dispatch Core, Five-Type Catalog Schema
`kingfish` implements exactly three dispatch mechanisms — SSH-passthrough
(via a shared Wishlist gateway), in-process embedded-view, and CLI-exec —
and SSH-passthrough/CLI-exec MUST share one underlying "suspend-and-exec
external process" driver core (suspend terminal control, exec, wait,
restore), not duplicated implementations. The catalog's interface schema
is exactly five flat, per-type entries: `ssh-passthrough` (`host`, `port`,
`target`), `embedded-view` (`viewID`), `cli-exec` (`binaryPath`), `web`
(`url`), and `none` (no fields, never written to the catalog). New
dispatch mechanisms or catalog interface types MUST NOT be added without a
research doc establishing the gap an existing mechanism/type cannot cover.
**Rationale**: A shared driver core means any future fix (e.g.
terminal-resize forwarding) benefits both SSH-passthrough and CLI-exec
automatically; a closed, flat schema keeps the catalog simple to validate
and keeps every dispatch path mechanically predictable.

### V. Glow-Derived UX Convention and Theme Consistency
Every embedded view MUST follow the shared global UX convention adopted
from Glow: `Esc`/`q` steps back one level (returning to the launcher at an
app's top level), `?` toggles a two-column help-overlay drawer, and a
persistent one-line status bar shows context-sensitive hints/feedback.
Apps MAY own a full nested screen stack internally; `kingfish` does not
impose a shared stack-management library. Cross-app notifications use the
shared `shell.NotificationMsg{Source, Text, Level, Timestamp, Type,
Fields}` type delivered via `tea.Program.Send`, queued and flushed to the
status bar only once the shell regains the terminal (no real-time
interrupt during a suspended SSH-passthrough/CLI-exec session). Theme
config (Lip Gloss-based, including the `notifications` icon-theming
section) is read from one shared config file by every in-process view and
by CLI-exec'd binaries (`kingfish`-built, so sharing config is trivial);
SSH-passthrough targets render entirely server-side with their own
styling and are out of scope for theme propagation.
**Rationale**: A consistent navigation/feedback convention across
independently-built embedded views is what makes many apps feel like one
coherent shell rather than a loose collection of subprocesses; reusing
Glow's proven convention avoids inventing and re-litigating a new one.

### VI. Repo Boundary — Shell and Owner-Side Adapters Only
`kingfish` holds the launcher, the app-catalog *client* (read path only),
all three dispatch drivers, the compile-time `ViewFactory`/built-in
registry, the Lip Gloss theme system, the notification model, and the
owner's compiled-in embedded-view adapters for independently-deployed apps
(importing their published, non-`internal/` Go client packages — e.g.
`pocket`'s stash client, `rebus`'s chat client). `kingfish` MUST NOT hold:
any backend/deployment infrastructure (that is `skipper`'s domain — the
persisted Kustomize bases, the app-catalog *write* path, and the
research/feature pipeline that produced this shell's own design remain in
`skipper`'s repo); the actual source of any independently-deployed app
(that lives in that app's own repo, e.g. `pocket`, `rebus`); or a second
copy of any reference pattern this shell draws on (`bbb-le`,
`rook-reference`, `sight`, `glow`, `wishlist` are referenced, never
forked/vendored). `skipper`'s `skipper tui new <repo-name>` generator
command scaffolds a `kingfish`-pattern repo once; after that single
invocation `skipper` has no further lifecycle role over it.
**Rationale**: Each app/layer in this owner's platform has a genuinely
different deployment target and lifecycle; collapsing shell, backend, and
adapters into one repo would obscure those differences and contradict the
platform's repo-separation convention.

### VII. Secure-by-Default, Least Privilege
`kingfish` and everything it talks to MUST default to the least-privileged,
least-exposed posture: identity is SSH-public-key-based (never an IdP
account) for TUI/SSH-passthrough access; no long-lived credential ever
leaves the client (an SSH private key signs an auth challenge locally and
is never transmitted; session tokens, where applicable, are held
in-memory only and discarded on process exit); the admin role that can
invite/revoke keys is backend-only and separate from application access;
any embedded-view adapter for a web-facing backend (e.g. a future chat web
client) uses WebAuthn/passkeys, not the SSH key directly, tied to the same
owner-controlled identity registry. No secrets, kubeconfigs, or
service-account keys are ever committed to this repo.
**Rationale**: `kingfish` is the owner's single front door into every
other app on the platform — a lapse here has outsized blast radius across
every app reachable through it.

### VIII. Test-First Development (NON-NEGOTIABLE)
Tests MUST be written before implementation, MUST be confirmed to fail for
the right reason, and only then is implementation written to make them
pass — red-green-refactor, strictly. This applies to every dispatch
driver, the catalog client's cache-with-fallback logic, the notification
queue/flush behavior, and every embedded-view adapter. No feature, fix, or
refactor lands without a failing test demonstrating the gap it closes.
Once real build/test/lint commands exist they MUST be recorded in
`AGENTS.md` (see "Build / Test / Lint") and kept current.
**Rationale**: `kingfish` is the owner's only interface to the rest of the
platform — a regression here blocks access to every app behind it, not
just one feature.

## Security & Operational Posture

`kingfish` runs on the owner's own development machine, not a constrained
or headless-only environment. No static credentials of any kind — SSH
keys, WebAuthn credentials, and the app-catalog's own read credential are
the only supported identity/auth mechanisms. The catalog-client's read
path MUST degrade gracefully (stale-cache fallback) rather than blocking
the shell's launch on a catalog-source outage. SSH-passthrough sessions
hand the entire terminal to an external process; `kingfish` MUST NOT
attempt to render anything (including a notification) during that
session — discovery on return, not mid-session interruption, is the
deliberate, owner-chosen behavior.

## Decision Recording & Research Workflow

The standard path from idea to shipped capability in `kingfish` is a fixed
pipeline — steps are not skipped, reordered, or collapsed, even for small
features:

1. **Numbered research discussion document** — open (or extend) a numbered
   doc under `specs/research/` (copied from `specs/research/research-template.md`
   when starting a new one — the `.claude/skills/tech-research/SKILL.md`
   skill automates this), with every section filled in, including a
   dedicated Web Citations section for any external source consulted.
   Confirmed decisions — including supersessions of earlier ones — MUST be
   appended to that document's Decision Log with date, decision,
   rationale, and owner; superseded entries are kept (marked
   **Superseded**) rather than deleted.
2. **Feature item creation** — once the research settles a buildable shape,
   create a feature item under `specs/features/`, copied from
   `specs/features/TEMPLATE.md`, that points back to the confirmed
   decisions in the research doc rather than restating or re-deciding
   them.
3. **Roadmap inclusion** — add the new feature item to
   `specs/research/roadmap.md` in its dependency-ordered place, so the
   roadmap stays the single, current view of "what's next" and "where we
   are."
4. **Architecture sync** — update `specs/research/architecture.md` with any
   resulting changes to the reference diagrams/call-flows *before*
   implementation starts.
5. **Spec Kit workflow** — only then start the Spec Kit (speckit) workflow
   (`/speckit.specify` → `/speckit.clarify` → `/speckit.plan` →
   `/speckit.tasks` → `/speckit.implement`, etc.) to turn the now-settled
   feature item into spec/plan/tasks artifacts and drive implementation.
   See https://github.com/github/spec-kit/blob/main/spec-driven.md for the
   spec-driven-development process this workflow implements.

`AGENTS.md` is the canonical, opencode-loaded project-instructions file
and the living source of truth for conventions and build/test/lint
commands; `CLAUDE.md` MUST be kept in sync with it rather than allowed to
drift. Both files — and this pipeline description itself — are updated
alongside the code that makes their current "not yet established"
sections concrete.

## Release Process

Each release MUST be packaged as a directory `specs/releases/X.XX-name/`,
containing exactly:

1. **Final feature list** — the definitive list of capabilities shipped in
   that release, each entry pointing back to its `specs/features/` item.
2. **Release notes** — a human-readable summary of what changed and why,
   written for the owner/operator as the consumer (no external-user or
   marketing framing — consistent with Principle I).
3. **Unit and integration tests** — both layers, exercising the release's
   capabilities end to end, per Principle VIII; a release is not "final"
   until both exist and pass.
4. **Usage guide** — how to install, configure, and run `kingfish` with
   that release's capabilities, including how the owner's embedded-view
   adapters get added as the apps they wrap (`pocket`, `rebus`, etc.) land.

Alongside the release directory, every release MUST add an entry to the
root `CHANGELOG.md`, using the scaffold in
`specs/releases/CHANGELOG-TEMPLATE.md` — one line item per shipped
capability, each linking back to its `specs/features/` item, with a
**Deferred** category for anything originally in-scope that got pushed
out. The `.claude/skills/release-tracking/SKILL.md` skill automates both
the release-readiness check and this changelog step; before any
implementation work begins, that skill's scope-alignment gate (or the
equivalent manual check) MUST confirm the work traces to an existing
`specs/features/` item, roadmap entry, or referenced issue.

## Governance

This constitution supersedes any ad hoc convention or prior practice where
the two conflict. Amendments require: (1) a proposed change to this file
with a clear rationale, (2) a version bump per the policy below, (3)
propagation of any changed rule into `AGENTS.md`, `CLAUDE.md`, and the
affected `.specify/templates/*` files in the same change set, and (4) a
Decision Log entry in the relevant research document if the amendment
reflects a new or changed architectural/technical decision.

Versioning policy (semantic versioning for governance):
- **MAJOR** — a principle is removed or redefined in a backward-incompatible
  way (e.g., introducing dynamic plugin loading, reversing the
  no-long-lived-credentials posture, or merging shell and backend source
  into one repo).
- **MINOR** — a new principle or section is added, or existing guidance is
  materially expanded.
- **PATCH** — wording, clarification, typo, or other non-semantic
  refinement.

Every plan, spec, task breakdown, or research document that touches an
area governed by a principle above MUST state how it complies, or document
and justify any deviation as a deliberate, scoped exception. The project
owner checks new work against these principles before merging — complexity
that cannot be justified against Principle I is the default reason to push
back. Use `AGENTS.md` for day-to-day runtime development guidance; this
constitution governs the *non-negotiable* rules beneath it.

**Version**: 1.0.0 | **Ratified**: 2026-06-24 | **Last Amended**: 2026-06-24
