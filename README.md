# kingfish

`kingfish` is a TUI interface into a development, sandbox, or production deployment on Google Cloud Platform. It is an application launcher, app-catalog client, and unified dispatch layer for everything that platform's owner runs day to day from a terminal.

This file is the **user** documentation: what `kingfish` is, how to get
it, and how to run it. If you're contributing to `kingfish` itself (not
just using it), see [AGENTS.md](AGENTS.md) and [CLAUDE.md](CLAUDE.md)
instead.

## Status

No implementation exists yet. `kingfish`'s design is fully settled (see
[specs/research/](specs/research/) and [specs/features/](specs/features/)),
but the Go module, binary, and build/release pipeline have not been
built. This README will be kept current as real capabilities ship —
installation and usage instructions below will fill in as they become
true, not before.

## What it does

- **Launcher** — one flat list of built-in apps (e.g. a Markdown reader,
  compiled into the binary) and dynamically discovered, independently
  deployed apps, built-ins first.
- **App catalog** — discovers what's deployed via a durable catalog
  document, with local cache-with-fallback so the launcher stays usable
  even if the catalog source is briefly unreachable.
- **Three dispatch mechanisms** behind one shared driver core:
  SSH-passthrough (via a shared Wishlist gateway), in-process embedded
  views (compile-time only, no plugins), and CLI-exec (shelling out to a
  local binary).
- **Consistent UX and theming** across every app it hosts — a
  Glow-derived navigation convention and a shared Lip Gloss theme,
  including configurable notification icons.

See [specs/research/architecture.md](specs/research/architecture.md) for
the full component diagram and [specs/research/roadmap.md](specs/research/roadmap.md)
for what's built vs. planned.

## Installation

Not yet available — no release has shipped. Releases are published via
GitHub's build-and-release pipeline (GitHub Actions) and tagged with
semantic versions (`vX.Y.Z`); once a release exists, install instructions
will be documented here.

## Usage

Not yet available — pending the first implemented release. See
[specs/research/roadmap.md](specs/research/roadmap.md) for the current
build sequence.