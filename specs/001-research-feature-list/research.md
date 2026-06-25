# Phase 0 Research: Derive `specs/features/` list from `specs/research/`

No Technical Context field was marked `NEEDS CLARIFICATION` — this is a
documentation/spec-scaffolding feature with no language, dependency, or
platform unknowns. One genuine design question remained open going into
this phase: `specs/features/TEMPLATE.md` is referenced by `AGENTS.md` and
the constitution but has never existed in this repo (confirmed absent
during the initial Claude-configuration pass, and again absent in
`monamaret/skipper` itself, which only describes it). That shape question
is resolved below.

## Decision: `specs/features/TEMPLATE.md` shape

**Decision**: A feature item has exactly these sections, in this order:
`# Feature: <name>`, **Status** (`Not started` / `In progress` /
`Shipped`), **Source** (links to the research doc(s) and specific
Decision Log entry/entries that justified it — required, never empty),
**Scope** (a checklist of concrete, buildable sub-items), **Acceptance
Criteria** (testable, Given/When/Then or plain assertions), **Out of
Scope** (explicitly deferred sub-items, with a pointer to where they're
tracked if anywhere), **Constitution Compliance** (one line per governing
principle, mirroring the Constitution Check table shape already used in
`plan.md`), and **Dependencies** (other feature items that must ship
first, per `roadmap.md`'s dependency order).

**Rationale**: The constitution's "Decision Recording & Research
Workflow" step 2 requires a feature item to point "back to the confirmed
decisions in the research doc rather than restating or re-deciding them"
— making **Source** a mandatory, non-empty section is the direct
enforcement of that rule. The `release-tracking` skill's release-closing
step checks that "every feature item bundled in the release must
actually be shipped (its Scope checklist complete, acceptance criteria
met)" — which presupposes a feature item has exactly those two sections
in checklist form, so this shape is not a new invention, it's making an
already-assumed structure concrete. **Constitution Compliance** mirrors
the table format `plan.md`'s "Constitution Check" already establishes in
this repo, for consistency across artifact types rather than inventing a
second compliance-statement format.

**Alternatives considered**:
- *Reuse `specs/research/research-template.md`'s full shape for feature
  items too* — rejected. That template is for *open* research questions
  (Libraries & Stack comparisons, Risks & Mitigations, Web Citations);
  by the time a feature item exists, the research is already `Complete`
  and those sections would be empty or duplicative. A feature item needs
  only the implementation-scoping fields a settled decision still
  requires (Scope, Acceptance Criteria, Dependencies), not the
  decision-making apparatus that produced it.
- *Reuse the generic Spec Kit `spec-template.md` (user stories,
  priorities, Key Entities) for each feature item* — rejected. That
  template is built for product-style features with user-facing
  scenarios; `kingfish`'s feature items describe internal shell
  capabilities whose "user" is always the same owner/operator, so
  priority-ranked user stories add format overhead without adding real
  information. `spec-template.md` remains the right shape one level up —
  for the Spec Kit work *this* feature itself uses (`spec.md`,
  this `plan.md`) — just not for the `specs/features/` items it produces.
- *Skip the separate file; track each capability as a single line in
  `roadmap.md` §1 only* — rejected. The constitution's pipeline
  explicitly requires a `specs/features/` item as its own artifact before
  `roadmap.md` inclusion (steps 2 and 3 are sequential, not collapsed),
  and the `release-tracking` skill's scope-alignment gate checks for a
  `specs/features/*.md` item specifically, not a roadmap line alone.

## Decision: capability-to-feature-item mapping

**Decision**: One feature item per `roadmap.md` §1 bullet, in the same
order: (1) launcher and built-in app registry, (2) app-catalog client,
(3) shared suspend-and-exec dispatch core (covering all three dispatch
mechanisms), (4) Lip Gloss theme system and Glow-derived UX convention,
(5) cross-app notification model, (6) notification icon/emoji theming,
(7) the Soft Serve SSH-passthrough test case. `005-tui-shell-repo-
boundary-and-naming.md` yields no item.

**Rationale**: `roadmap.md` §1 already reflects the granularity the
project owner chose when that roadmap was written (one bullet per
independently-shippable slice, already dependency-ordered) — re-deriving
a different split from the research docs directly would risk a
granularity mismatch against the roadmap this feature is also updating in
the same change (FR-005). Reusing the existing bullets keeps `spec.md`'s
SC-001 ("every capability named in `roadmap.md` §1... has exactly one
corresponding `specs/features/` item") true by construction.

**Alternatives considered**:
- *One feature item per research doc* (four items, `001`–`004`) —
  rejected per FR-002: `002-tui-shell-dispatch-and-catalog.md` alone
  spans at least three roadmap bullets (dispatch core, theme/UX, and
  contributes to the catalog-client item), so a doc-level split would
  bundle independently-buildable, independently-testable capabilities
  into one oversized item.
- *One item per Decision Log entry* — rejected as too fine-grained; many
  Decision Log entries (e.g. individual theme-propagation or
  catalog-refresh-cadence calls) are sub-decisions within one buildable
  capability, not separately shippable slices.

## Output

All unknowns resolved. No `NEEDS CLARIFICATION` markers remain. Proceeding
to Phase 1.
