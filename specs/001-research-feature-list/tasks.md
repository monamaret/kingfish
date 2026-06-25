---

description: "Task list for feature implementation"
---

# Tasks: Derive `specs/features/` list from `specs/research/`

**Input**: Design documents from `/specs/001-research-feature-list/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, quickstart.md (all present; no `contracts/` — purely internal documentation, no external interface)

**Tests**: Not included. This is a documentation/spec-scaffolding feature with no source code (per `plan.md`'s Technical Context); correctness is validated by `quickstart.md`'s four checks against `spec.md`'s Success Criteria, run in the Polish phase below.

**Organization**: Tasks are grouped by user story (`spec.md`'s US1/US2/US3) to enable independent implementation and verification of each.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)
- File paths are exact and relative to the repo root

## Path Conventions

Single, documentation-only "project" — every path is under `specs/`. No `src/`/`tests/` directories are created or touched.

## Phase 1: Setup

**Purpose**: Create the directory this feature populates

- [X] T001 Create the `specs/features/` directory (sibling to the existing `specs/research/` and `specs/releases/`)

---

## Phase 2: Foundational (Blocking Prerequisite)

**Purpose**: The template every feature item is instantiated from — MUST exist before any item is created

**⚠️ CRITICAL**: No user-story task in Phase 3 can begin until this phase is complete

- [X] T002 Create `specs/features/TEMPLATE.md` with the sections decided in `research.md`'s "Decision: `specs/features/TEMPLATE.md` shape": `# Feature: <name>`, **Status**, **Source** (required, non-empty — research doc + Decision Log citation), **Scope** (checklist), **Acceptance Criteria**, **Out of Scope**, **Constitution Compliance** (table mirroring `plan.md`'s Constitution Check), **Dependencies**

**Checkpoint**: Template ready — feature-item creation (Phase 3) can now begin

---

## Phase 3: User Story 1 - Turn confirmed research decisions into buildable feature items (Priority: P1) 🎯 MVP

**Goal**: One `specs/features/NNN-name.md` item per independently-buildable capability already confirmed in `specs/research/001`–`004`, each citing the specific Decision Log entries that justified it.

**Independent Test**: Every item under `specs/features/` (excluding `TEMPLATE.md`) exists, is non-empty, and its `## Source` section cites at least one real Decision Log entry — verifiable without touching `roadmap.md` or doing the US2/US3 work.

### Implementation for User Story 1

- [X] T003 [P] [US1] Create `specs/features/001-launcher-and-builtin-registry.md` from `TEMPLATE.md` — Source: `specs/research/002-tui-shell-dispatch-and-catalog.md` Decision Log entries on the compiled-in built-in app registry and the unified flat launcher list (built-ins first, reserved-`viewID` collision handling)
- [X] T004 [P] [US1] Create `specs/features/002-app-catalog-client.md` from `TEMPLATE.md` — Source: `specs/research/001-hybrid-tui-layer.md` Decision Log entry on the durable-static-artifact catalog architecture, and `specs/research/002-tui-shell-dispatch-and-catalog.md` Decision Log entries on the five-type catalog schema and launch-only refresh cadence
- [X] T005 [P] [US1] Create `specs/features/003-shared-dispatch-core.md` from `TEMPLATE.md` — Source: `specs/research/002-tui-shell-dispatch-and-catalog.md` Decision Log entries on the shared suspend-and-exec driver core (SSH-passthrough + CLI-exec) and the Wishlist shared network-multiplexing layer
- [X] T006 [P] [US1] Create `specs/features/004-theme-system-and-ux-convention.md` from `TEMPLATE.md` — Source: `specs/research/002-tui-shell-dispatch-and-catalog.md` Decision Log entries on the Glow-derived UX convention (`Esc`/`q`, `?` drawer, status bar) and the mechanism-split theme-propagation decision
- [X] T007 [P] [US1] Create `specs/features/005-cross-app-notification-model.md` from `TEMPLATE.md` — Source: `specs/research/003-shell-notification-and-sync-freshness-model.md` Decision Log entries on `shell.NotificationMsg`/`tea.Program.Send`, queue-and-flush-on-return, and the per-view `RefreshOnReentry` opt-in
- [X] T008 [P] [US1] Create `specs/features/006-notification-icon-theming.md` from `TEMPLATE.md` — Source: `specs/research/004-notification-and-theming-customization.md` Decision Log entries on the `notifications` theme-file section, the `Type`/`Fields` message extension, and the icon resolution order
- [X] T009 [P] [US1] Create `specs/features/007-soft-serve-ssh-passthrough.md` from `TEMPLATE.md` — Source: `specs/research/001-hybrid-tui-layer.md` Decision Log entry on category 4 (TUI-only Kubernetes apps), and `specs/research/002-tui-shell-dispatch-and-catalog.md` Decision Log entry confirming SSH-passthrough stays in v1 with Soft Serve as its sole justification

**Checkpoint**: All seven feature items exist and are independently verifiable (SC-001, SC-002) — User Story 1 is complete and testable on its own.

---

## Phase 4: User Story 2 - Don't fabricate a feature item where no buildable capability exists (Priority: P2)

**Goal**: Confirm `005-tui-shell-repo-boundary-and-naming.md` (a repo-boundary/naming decision, not a buildable capability) yields no feature item.

**Independent Test**: `grep -l "005-tui-shell-repo-boundary-and-naming" specs/features/*.md` returns no output.

### Implementation for User Story 2

- [X] T010 [US2] Verify no file under `specs/features/` cites `005-tui-shell-repo-boundary-and-naming.md` as a Source (run the `quickstart.md` SC-003 check); confirm its content remains reflected only in `.specify/memory/constitution.md` Principle VI and `AGENTS.md`'s Repo Boundary guidance, with no new file added on its behalf

**Checkpoint**: SC-003 holds — User Story 2 verified independently of US1/US3.

---

## Phase 5: User Story 3 - Keep the roadmap as the single current view of "what's next" (Priority: P3)

**Goal**: Every existing `specs/research/roadmap.md` §1 bullet links to its corresponding new feature item, in the same dependency order already established there.

**Independent Test**: `awk` scan of `roadmap.md` §1 (per `quickstart.md` SC-004) finds zero bullets without a `specs/features/` link.

### Implementation for User Story 3

> Same file (`specs/research/roadmap.md`) for all seven edits below — sequential, not parallelizable.

- [X] T011 [US3] Add a `specs/features/001-launcher-and-builtin-registry.md` link to `specs/research/roadmap.md` §1's "Launcher and built-in app registry" bullet
- [X] T012 [US3] Add a `specs/features/002-app-catalog-client.md` link to `roadmap.md` §1's "App-catalog client" bullet
- [X] T013 [US3] Add a `specs/features/003-shared-dispatch-core.md` link to `roadmap.md` §1's "Shared suspend-and-exec dispatch core" bullet
- [X] T014 [US3] Add a `specs/features/004-theme-system-and-ux-convention.md` link to `roadmap.md` §1's "Lip Gloss theme system and Glow-derived UX convention" bullet
- [X] T015 [US3] Add a `specs/features/005-cross-app-notification-model.md` link to `roadmap.md` §1's "Cross-app notification model" bullet
- [X] T016 [US3] Add a `specs/features/006-notification-icon-theming.md` link to `roadmap.md` §1's "Notification icon/emoji theming" bullet
- [X] T017 [US3] Add a `specs/features/007-soft-serve-ssh-passthrough.md` link to `roadmap.md` §1's "Soft Serve as the v1 SSH-passthrough test case" bullet

**Checkpoint**: SC-004 holds — all three user stories now independently verifiable and complete.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Final validation across all three user stories

- [X] T018 Run all four `quickstart.md` checks (SC-001–SC-004) end to end and confirm zero `MISSING`/`BROKEN`/`ORPHANED` output

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately
- **Foundational (Phase 2)**: Depends on Setup — BLOCKS Phase 3 (no item can be created without `TEMPLATE.md`)
- **User Story 1 (Phase 3)**: Depends on Foundational completion. No dependency on US2/US3.
- **User Story 2 (Phase 4)**: Depends on Phase 3 completion (it verifies the *absence* of a file, which is only meaningful once Phase 3's files exist). No dependency on US3.
- **User Story 3 (Phase 5)**: Depends on Phase 3 completion (it links to files Phase 3 creates). Independent of US2 — may run before, after, or interleaved with Phase 4.
- **Polish (Phase 6)**: Depends on all three user stories being complete.

### Parallel Opportunities

- T003–T009 (all of Phase 3) are mutually parallel — seven different files, no dependency on each other, only on T002.
- T011–T017 (Phase 5) all touch the same file (`roadmap.md`) and MUST run sequentially, not in parallel.
- Phase 4 (T010) and Phase 5 (T011–T017) have no dependency on each other and may be done in either order once Phase 3 is complete.

---

## Parallel Example: User Story 1

```bash
# Launch all seven feature-item creation tasks together:
Task: "Create specs/features/001-launcher-and-builtin-registry.md from TEMPLATE.md"
Task: "Create specs/features/002-app-catalog-client.md from TEMPLATE.md"
Task: "Create specs/features/003-shared-dispatch-core.md from TEMPLATE.md"
Task: "Create specs/features/004-theme-system-and-ux-convention.md from TEMPLATE.md"
Task: "Create specs/features/005-cross-app-notification-model.md from TEMPLATE.md"
Task: "Create specs/features/006-notification-icon-theming.md from TEMPLATE.md"
Task: "Create specs/features/007-soft-serve-ssh-passthrough.md from TEMPLATE.md"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (`TEMPLATE.md`) — CRITICAL, blocks everything else
3. Complete Phase 3: all seven feature items
4. **STOP and VALIDATE**: confirm SC-001/SC-002 (item count, every item cites a real Decision Log entry)
5. This alone already gives the roadmap real, citable feature items to work from — US2/US3 add bookkeeping, not new capability

### Incremental Delivery

1. Setup + Foundational → template ready
2. User Story 1 → validate independently (MVP)
3. User Story 2 → verify no `005` item slipped in
4. User Story 3 → link `roadmap.md`, validate SC-004
5. Polish → run all four `quickstart.md` checks together

---

## Notes

- [P] tasks = different files, no dependencies — applies cleanly to T003–T009, not to T011–T017 (same file)
- Every Phase 3 task's "Source" must resolve to a real, dated Decision Log entry — never invent one (constitution's Decision Recording & Research Workflow; `spec.md` FR-003)
- No task in this list touches `005-tui-shell-repo-boundary-and-naming.md`'s Decision Log itself — only T010 reads it, to confirm absence of a citation, never to add one
- Commit after each phase, not each individual task — phases are the natural checkpoint boundaries here
