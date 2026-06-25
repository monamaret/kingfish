# Implementation Plan: Derive `specs/features/` list from `specs/research/`

**Branch**: `001-research-feature-list` | **Date**: 2026-06-24 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/001-research-feature-list/spec.md`

## Summary

Create the missing `specs/features/TEMPLATE.md` scaffold, then derive one
`specs/features/NNN-name.md` feature item per independently-buildable
capability already confirmed in `specs/research/001-hybrid-tui-layer.md`
through `004-notification-and-theming-customization.md` (the seven
capabilities already enumerated in `roadmap.md` §1), each citing the
specific research-doc Decision Log entries that justified it rather than
re-deciding anything inline. `005-tui-shell-repo-boundary-and-naming.md`
is excluded — it's a repo-boundary/naming decision, not a buildable
capability, and is already reflected in the constitution and `AGENTS.md`.
`roadmap.md` §1 is then updated so every existing bullet links to its new
feature item. This is a documentation/spec-scaffolding change only — no
implementation source code is written.

## Technical Context

**Language/Version**: N/A — this feature produces Markdown documentation
artifacts only; no source code is written.

**Primary Dependencies**: N/A — no new dependency of any kind.

**Storage**: N/A — plain Markdown files under `specs/features/`, the same
storage model every other artifact in this repo already uses.

**Testing**: N/A in the automated sense — there is no code to unit-test.
Correctness is validated against this feature's own Success Criteria
(SC-001–SC-004 in `spec.md`): every roadmap capability has exactly one
feature item, every item cites a real Decision Log entry, no item exists
for `005`, and `roadmap.md` has zero orphaned bullets.

**Target Platform**: N/A — repository documentation, not a runtime
artifact.

**Project Type**: Documentation/spec-scaffolding (single project; no
`src/`, no frontend/backend split).

**Performance Goals**: N/A.

**Constraints**: Must not invent or restate a decision beyond what's
already confirmed in a research doc's Decision Log (constitution's
"Decision Recording & Research Workflow," step 2: "points back to the
confirmed decisions in the research doc rather than restating or
re-deciding them"). Must not reopen or amend any research doc's Decision
Log — only adding a cross-link from `roadmap.md` is in scope.

**Scale/Scope**: Seven feature items (per `roadmap.md` §1's existing
bullet count) plus the one missing template file; zero items for `005`.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle / Section | Status | Notes |
| --- | --- | --- |
| I. Single-Owner, Minimal-Dependency Bias | PASS | No dependency, abstraction, or generalization is introduced — this is a documentation pass deriving items from already-confirmed decisions. |
| II. Compile-Time-Only Extensibility | N/A | No code, no `ViewFactory`/registry changes. |
| III. Catalog-Driven Discovery | N/A | No catalog-client behavior touched. |
| IV. Unified Dispatch Core / Catalog Schema | N/A | No dispatch-mechanism or schema change — feature items *describe* `002`'s already-confirmed schema, they don't alter it. |
| V. Glow-Derived UX Convention | N/A | No UX/theme code touched. |
| VI. Repo Boundary | PASS | All new items describe work that belongs in *this* repo (the shell itself); none describe backend/infra work that would belong in `skipper`'s. |
| VII. Secure-by-Default, Least Privilege | N/A | No credential, auth, or security-relevant surface touched. |
| VIII. Test-First Development | PASS (analogous) | No implementation code exists yet to test red-green-refactor; the equivalent gate here is satisfied by Success Criteria SC-001–SC-004 in `spec.md`, checked before this feature is considered done — the same role a failing test would play for code. |
| Decision Recording & Research Workflow | PASS | This *is* step 2 of that workflow ("Feature item creation") — directly implementing the pipeline rather than deviating from it. Every new item is required (FR-003) to cite a specific Decision Log entry, never invent one. |
| Release Process | N/A | No release is being cut; this feature only reaches as far as the roadmap, not a shipped capability. |

No violations — all gates pass or don't apply. No entries needed in
Complexity Tracking below.

**Post-Phase-1 re-check**: `research.md` and `data-model.md` introduced no
new dependency, code, or backend/credential surface — the gate table
above is unchanged after design.

## Project Structure

### Documentation (this feature)

```text
specs/001-research-feature-list/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output — skipped, see Phase 1 below
└── tasks.md             # Phase 2 output (/speckit-tasks command — NOT created by /speckit-plan)
```

### Source Code (repository root)

This feature touches only the `specs/` tree — there is no `src/`, no
frontend/backend split, and no Option 1/2/3 code-project structure
applies. The concrete change set:

```text
specs/
├── features/                                          # NEW directory
│   ├── TEMPLATE.md                                     # NEW — created first (FR-001)
│   ├── 001-launcher-and-builtin-registry.md            # NEW (FR-002, FR-003)
│   ├── 002-app-catalog-client.md                       # NEW
│   ├── 003-shared-dispatch-core.md                     # NEW
│   ├── 004-theme-system-and-ux-convention.md           # NEW
│   ├── 005-cross-app-notification-model.md             # NEW
│   ├── 006-notification-icon-theming.md                # NEW
│   └── 007-soft-serve-ssh-passthrough.md                # NEW
└── research/
    └── roadmap.md                                       # MODIFIED — §1 bullets gain feature-item links (FR-005)
```

**Structure Decision**: Single documentation-only structure — a new
`specs/features/` directory, sibling to the existing `specs/research/`
and `specs/releases/` directories, holding the template and seven items.
No source code directories are created or modified. Numbering matches
`roadmap.md` §1's existing dependency order (launcher → catalog client →
dispatch core → theme/UX → notification model → notification theming →
Soft Serve test case), consistent with FR-002's "one item per
independently-buildable capability, not one per research doc."

## Complexity Tracking

No violations — table intentionally left empty.
