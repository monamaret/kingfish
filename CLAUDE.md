# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working
with code in this repository.

## Project state

`kingfish` does not yet have implementation source — this is the initial
agent/workflow configuration pass, brought over from
`github.com/monamaret/skipper`'s research pipeline (the docs that named
and bounded this shell). See `AGENTS.md`'s "Build / Test / Lint" section
for the real commands once the Go module exists; that section is the
source of truth and is updated as soon as it does.

## Repo layout

- `README.md` — the "must read" **user** documentation (installation,
  configuration, day-to-day usage). This is the canonical doc for anyone
  *using* `kingfish`, distinct from `AGENTS.md`/`CLAUDE.md`, which are
  contributor/agent-facing. Keep it current as real capabilities ship —
  don't let user-relevant instructions live only in this file.
- `AGENTS.md` — the canonical project instructions file. Treat it as the
  source of truth for project conventions — extend/update it alongside
  this file rather than letting the two drift apart.
- `.specify/memory/constitution.md` — the non-negotiable project
  principles (single-owner/minimal-dependency bias, compile-time-only
  extensibility, catalog-driven discovery with cache-with-fallback, the
  unified dispatch core and five-type catalog schema, the Glow-derived UX
  convention and theme consistency, the shell/owner-adapter repo boundary,
  secure-by-default/least-privilege, and test-first development). Read
  this before proposing architecture or scope changes.
- `specs/research/` — five research docs brought over from `skipper`,
  renumbered into this repo's own sequence, that designed and bounded
  this shell:
  - `001-hybrid-tui-layer.md` — the four TUI usage categories and which
    interaction model (SSH-session-served vs. stateless client) each
    maps to, plus the app-catalog architecture.
  - `002-tui-shell-dispatch-and-catalog.md` — the three-dispatch-mechanism
    taxonomy, the five-type catalog schema, multi-screen app support, and
    theme propagation rules.
  - `003-shell-notification-and-sync-freshness-model.md` — the shared
    `shell.NotificationMsg` convention, SSH-passthrough visibility, and
    the per-view `RefreshOnReentry` opt-in.
  - `004-notification-and-theming-customization.md` — the notification
    icon/emoji theming schema extending the Lip Gloss theme file.
  - `005-tui-shell-repo-boundary-and-naming.md` — the decision that named
    this repo `kingfish` and drew its boundary against `skipper`'s.
  - `research-template.md` — the template for any new numbered doc.
- `specs/releases/CHANGELOG-TEMPLATE.md` — the changelog entry scaffold;
  `CHANGELOG.md` (repo root) gets one entry per release, newest first,
  following this scaffold. Every line item links back to the
  `specs/features/` item that justified it.
- `.claude/settings.json` — enabled Claude Code plugins for this repo, if
  any. `.claude/skills/speckit-*/` are Spec Kit's generated command
  surface, not hand-authored plugin config. `.claude/skills/tech-research/`
  and `.claude/skills/release-tracking/` are hand-authored project skills
  — see `AGENTS.md`'s "Skills" section. `.claude/settings.local.json` is
  machine-specific and must never be committed (see the policy note
  below).

### Local vs. project-level agent configuration

Only project-level, shared agent/workflow configuration is tracked here:
`.claude/settings.json`, `.claude/skills/`, `.specify/`. Personal or
machine-specific settings — `.claude/settings.local.json`,
editor-specific agent config (`.cursor/`, `.windsurf/`, `.clinerules/`,
etc.), or anything else that varies per developer/machine rather than per
project — must never be committed; `.gitignore` excludes the common cases
preventatively. If you find any of these tracked in git, remove them; if
you need a personal override, keep it untracked locally instead.

## Working in this repo

- Before writing implementation code, check whether `AGENTS.md` has been
  filled in with real conventions/build commands — it is meant to be the
  living guide.
- New capabilities or non-trivial technical decisions start with a
  research doc under `specs/research/`, based on
  `specs/research/research-template.md` — see the "Feature development
  process" in `AGENTS.md` and the "Decision Recording & Research
  Workflow" in the constitution.
- Every embedded view — built-in or owner-side adapter — is registered
  against a compile-time `ViewFactory`. Never propose dynamic/runtime
  plugin loading; that's an explicit non-goal (constitution Principle
  II).
- `kingfish` only ever *reads* the app catalog; it never writes to it.
  Catalog writes are `skipper`'s admin command's job, not this repo's.
- This repo holds only the shell itself and the owner's compiled-in
  embedded-view adapters for independently-deployed apps (e.g. future
  `pocket`/`rebus` clients). Never add backend/deployment infrastructure,
  another app's actual source, or a forked/vendored copy of a reference
  pattern (`bbb-le`, `rook-reference`, `sight`, `glow`, `wishlist`) here —
  see constitution Principle VI and
  `specs/research/005-tui-shell-repo-boundary-and-naming.md`.
- Never commit secrets, SSH private keys, or credentials of any kind —
  see the constitution's Security & Operational Posture section.
  Identity is SSH-public-key-based (TUI) or WebAuthn/passkey-based (any
  embedded adapter's web-facing backend) — never an IdP account, never a
  static long-lived credential.
- The `kingfish` binary is written in Go. `kingfish` is a local client —
  installed and run on the owner's own machine — never a deployed
  service; there is no container image or Kubernetes manifest for
  `kingfish` itself.
- Build artifacts and releases go through GitHub's build-and-release
  pipeline (GitHub Actions) only — never a manually-built local artifact
  pushed by hand. Feature work uses a branch (the Spec Kit `NNN-feature-
  name` convention); a shipped release gets a semver git tag (`vX.Y.Z`)
  pointing at the commit its `specs/releases/X.XX-name/` directory
  documents.
- **Never estimate human time.** Don't specify, guess, assume, or
  recommend how long a task/feature/piece of work will take — in any
  artifact (research docs, feature items, plans, tasks, roadmap, release
  notes) or in conversation. Scope and dependency order are fine to
  state; calendar/effort estimates are not.

<!-- SPECKIT START -->
**Active plan**: [specs/001-research-feature-list/plan.md](specs/001-research-feature-list/plan.md)
— derives the `specs/features/` list (template + seven items) from the
four design-bearing research docs and links them from
`specs/research/roadmap.md` §1. Documentation/spec-scaffolding only, no
source code. See that plan's Technical Context, Constitution Check, and
`specs/001-research-feature-list/research.md`/`data-model.md`/
`quickstart.md` for the full design.
<!-- SPECKIT END -->
