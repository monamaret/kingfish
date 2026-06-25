# Phase 1 Data Model: Derive `specs/features/` list from `specs/research/`

This feature has no runtime data model — every "entity" below is a
Markdown document and its relationships are Markdown cross-links, not
database records. Documented here for traceability per the Phase 1
template, not because any of it is stored or queried programmatically.

## Entities

### Feature Item

A single `specs/features/NNN-name.md` file, instantiated from
`specs/features/TEMPLATE.md` (see `research.md`'s shape decision).

| Field | Type | Required | Validation rule |
| --- | --- | --- | --- |
| `name` | string (file name slug) | yes | `NNN-kebab-case-name.md`; `NNN` is zero-padded, sequential, unique within `specs/features/` |
| `status` | enum: `Not started` / `In progress` / `Shipped` | yes | starts `Not started`; never `Shipped` until the `release-tracking` skill's readiness check passes |
| `source` | list of (research-doc filename, Decision Log entry date/summary) | yes, non-empty | every entry MUST resolve to a real Decision Log entry that exists in the cited research doc — never a fabricated citation (FR-003) |
| `scope` | checklist of strings | yes, non-empty | each line item independently checkable off as implementation proceeds |
| `acceptance_criteria` | list of testable statements | yes, non-empty | each statement verifiable without reading implementation source |
| `out_of_scope` | list of strings | optional | each entry SHOULD point to where the deferred sub-item is tracked (a research doc's Open Questions, or nothing if genuinely unplanned) |
| `constitution_compliance` | list of (principle, status, note) | yes | mirrors `plan.md`'s Constitution Check table shape |
| `dependencies` | list of feature-item references | optional | MUST be consistent with `roadmap.md` §1's existing dependency order |

**Relationships**:
- Feature Item *cites* one or more Research Doc Decision Log entries
  (many-to-many: one item can cite entries from more than one doc, e.g.
  the notification model item cites both `003` and `004`; one doc's
  entries can be cited by more than one item).
- Feature Item *is referenced by* exactly one Roadmap Entry (one-to-one,
  per this feature's scope — `roadmap.md` §1 already has exactly one
  bullet per capability).

**State transitions**: `Not started` → `In progress` → `Shipped`,
strictly forward, set manually by the project owner as implementation
proceeds (no automation in this feature's scope) and finalized by the
`release-tracking` skill at release-close time.

### Research Doc

An existing `specs/research/00N-*.md` file — read-only input to this
feature.

| Field | Type | Notes |
| --- | --- | --- |
| `filename` | string | one of `001-hybrid-tui-layer.md`, `002-tui-shell-dispatch-and-catalog.md`, `003-shell-notification-and-sync-freshness-model.md`, `004-notification-and-theming-customization.md` (`005` excluded, see Decision in `research.md`) |
| `status` | string | already `Complete` for all four — a precondition this feature relies on, not something it sets |
| `decision_log` | ordered list of (date, decision, rationale, owner) | the actual citation target for every Feature Item's `source` field |

**Relationships**: *cited by* zero or more Feature Items (one-to-many).
Never mutated by this feature beyond an additive cross-link, if any (this
feature does not add reverse-links from research docs back to feature
items — `roadmap.md` is the single place that linkage is surfaced, per
FR-005).

### Roadmap Entry

A single checklist line under `specs/research/roadmap.md` §1.

| Field | Type | Notes |
| --- | --- | --- |
| `text` | string | the existing bullet text, unchanged |
| `research_links` | list of research-doc links | already present, unchanged |
| `feature_item_link` | link to a Feature Item | NEW field this feature adds to every §1 bullet (FR-005) |

**Relationships**: *references* exactly one Feature Item (one-to-one, see
above) and one or more Research Docs (many-to-many, already existing).

## Validation rules summary (maps to `spec.md` Success Criteria)

- SC-001 ⇔ every Roadmap Entry in §1 has a non-null `feature_item_link`.
- SC-002 ⇔ every Feature Item's `source` field has at least one entry,
  and every entry resolves to a real Decision Log line.
- SC-003 ⇔ no Feature Item's `source` field cites
  `005-tui-shell-repo-boundary-and-naming.md`.
- SC-004 ⇔ zero Roadmap Entries in §1 with only `research_links` and no
  `feature_item_link`.
