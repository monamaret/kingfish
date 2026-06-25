# Feature Specification: Derive `specs/features/` list from `specs/research/`

**Feature Branch**: `001-research-feature-list`

**Created**: 2026-06-24

**Status**: Implemented

**Input**: User description: "review specs/research and create feature list"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Turn confirmed research decisions into buildable feature items (Priority: P1)

As the project owner, I want each independently-buildable capability already
confirmed across `specs/research/001-hybrid-tui-layer.md` through
`004-notification-and-theming-customization.md` turned into its own
`specs/features/NNN-name.md` item, so that `roadmap.md` and the Spec Kit
workflow (`/speckit-plan`, `/speckit-tasks`, `/speckit-implement`) have
concrete, traceable scope to work from instead of inline research prose.

**Why this priority**: Per the constitution's "Decision Recording & Research
Workflow," no Spec Kit work should start against a research doc directly —
a feature item is the required intermediate artifact. Without it, every
later step in the pipeline (roadmap, architecture sync, spec/plan/tasks) has
nothing concrete to point at.

**Independent Test**: Can be fully tested by confirming every feature item
under `specs/features/` exists, is non-empty, and its Scope section cites at
least one specific research-doc Decision Log entry — independently of
whether the roadmap or any later Spec Kit artifact has been touched yet.

**Acceptance Scenarios**:

1. **Given** the five complete research docs in `specs/research/`, **When**
   the feature list is generated, **Then** one `specs/features/NNN-name.md`
   item exists for each independently-buildable capability they confirm
   (launcher/built-in registry, app-catalog client, shared dispatch core,
   theme system + UX convention, notification model, notification icon
   theming, the Soft Serve SSH-passthrough test case).
2. **Given** a feature item under `specs/features/`, **When** its Scope
   section is read, **Then** it points back to the specific research doc
   and Decision Log entry that justified each scope line, rather than
   restating or re-deciding anything inline.

---

### User Story 2 - Don't fabricate a feature item where no buildable capability exists (Priority: P2)

As the project owner, I want `005-tui-shell-repo-boundary-and-naming.md` —
a repo-boundary/naming decision, not a buildable capability — excluded from
the feature list, so the list isn't padded with an item that has no
acceptance criteria of its own.

**Why this priority**: A feature item with no testable acceptance criteria
would violate the constitution's "no implementation proceeds against
unscoped work" gate and confuse the roadmap's dependency ordering.

**Independent Test**: Can be tested by confirming no
`specs/features/*.md` item's primary source is `005-tui-shell-repo-
boundary-and-naming.md` — its content remains reflected only in the
constitution and `AGENTS.md`, where it already is.

**Acceptance Scenarios**:

1. **Given** `005-tui-shell-repo-boundary-and-naming.md`'s content (already
   absorbed into the constitution's Principle VI and `AGENTS.md`), **When**
   the feature list is generated, **Then** no separate feature item is
   created for it.

---

### User Story 3 - Keep the roadmap as the single current view of "what's next" (Priority: P3)

As the project owner, I want `specs/research/roadmap.md` §1 updated to link
each new feature item in dependency order, so the roadmap stays the single,
current view of "what's next" rather than drifting out of sync with the
newly created feature items.

**Why this priority**: Lower priority than actually producing the items
(P1) and avoiding fabricated scope (P2) — this is a consistency/bookkeeping
step that depends on both of those being done first, not a blocker to them.

**Independent Test**: Can be tested by confirming every checklist line
already present in `roadmap.md` §1 ("First release — the shell itself")
links to the matching new `specs/features/` item, with no orphaned bullet
left pointing only at research docs.

**Acceptance Scenarios**:

1. **Given** the seven existing `roadmap.md` §1 bullets, **When** the
   feature list is generated, **Then** each bullet links to its
   corresponding new feature item in addition to its existing research-doc
   links.

### Edge Cases

- What happens when one research doc's decisions span more than one
  independently-buildable capability (e.g., `002-tui-shell-dispatch-and-
  catalog.md` covers both the catalog schema and the dispatch core)? →
  Split into separate feature items along the same capability boundaries
  `roadmap.md` §1 already uses, not one item per research doc.
- How does the process handle a capability whose design is split across
  multiple research docs (e.g., the notification model spans `003` and
  `004`)? → The feature item cites every contributing doc's Decision Log
  entries, not just the first one.
- What happens if a future research doc revises a decision a feature item
  already cited? → The feature item is updated to cite the superseding
  Decision Log entry; the superseded entry stays in the research doc
  (never deleted), per the constitution's Decision Recording Workflow.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The repository MUST gain a `specs/features/TEMPLATE.md`
  scaffold before any feature item is created, since `AGENTS.md` and the
  constitution already reference it but it does not yet exist in this
  repo.
- **FR-002**: The feature list MUST contain exactly one
  `specs/features/NNN-name.md` item per independently-buildable capability
  already confirmed in `specs/research/001-hybrid-tui-layer.md` through
  `004-notification-and-theming-customization.md` — not one item per
  research doc and not one item per individual Decision Log entry.
- **FR-003**: Each feature item's Scope/acceptance-criteria content MUST
  cite the specific research doc(s) and Decision Log entry/entries that
  justified it, rather than re-deriving or re-deciding anything inline.
- **FR-004**: The feature list MUST NOT include an item whose primary
  source is `005-tui-shell-repo-boundary-and-naming.md` — that doc's
  content is a repo-boundary/naming decision already reflected in the
  constitution and `AGENTS.md`, not a buildable capability.
- **FR-005**: `specs/research/roadmap.md` §1 MUST be updated so every
  existing bullet links to its corresponding new feature item, in the
  same dependency order already established there.
- **FR-006**: Each feature item MUST state how it complies with the
  constitution principle(s) it's governed by, per the constitution's
  Governance section ("Every plan, spec, task breakdown, or research
  document... MUST state how it complies").

### Key Entities

- **Feature item**: a `specs/features/NNN-name.md` file (from
  `specs/features/TEMPLATE.md`); fields include Scope, acceptance
  criteria, and explicit references back to the research doc(s)/Decision
  Log entries that justified it. Never restates a decision inline.
- **Research doc**: an existing, already-`Complete` `specs/research/00N-
  *.md` file — read-only input to this feature; never reopened or amended
  beyond an explicit cross-link addition.
- **Roadmap entry**: a checklist line in `specs/research/roadmap.md` §1;
  gains a link to its corresponding feature item but keeps its existing
  research-doc links and dependency position.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Every independently-buildable capability named in
  `roadmap.md` §1 (seven items as of this writing) has exactly one
  corresponding `specs/features/` item by the end of this feature.
- **SC-002**: 100% of created feature items' Scope sections cite at least
  one specific Decision Log entry by research-doc filename and date —
  zero feature items with unsourced scope.
- **SC-003**: Zero feature items are created for
  `005-tui-shell-repo-boundary-and-naming.md`.
- **SC-004**: `roadmap.md` §1 has zero orphaned bullets (every bullet
  links to both its research doc(s) and its new feature item) once this
  feature is complete.

## Assumptions

- `specs/features/TEMPLATE.md` does not exist yet in this repo (confirmed
  absent during initial Claude-configuration setup) and must be created
  as part of this feature, following the Scope/acceptance-criteria/
  research-reference shape implied by `AGENTS.md`'s "Feature development
  process" and the constitution's Decision Recording & Research Workflow.
- The granularity already established in `roadmap.md` §1 — seven bullets
  — is the right granularity for feature items; this feature does not
  introduce a finer or coarser split.
- This feature produces documentation/spec scaffolding only — no
  implementation code is written, and no existing research doc's Decision
  Log is reopened or amended (only cross-links are added).
- The owner-side embedded-view adapters (stash/chat) remain deferred,
  per `roadmap.md` §2, and are out of scope for this feature's item list.
