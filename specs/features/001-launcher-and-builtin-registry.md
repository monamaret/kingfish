# Feature: Launcher and built-in app registry

**Status:** Not started

## Source

- [`002-tui-shell-dispatch-and-catalog.md`](../research/002-tui-shell-dispatch-and-catalog.md) → Decision Log, 2026-06-24: "Purely local apps with no remote component at all (the Markdown reader) are discoverable via a small, fixed 'built-in app registry' compiled into the shell binary itself — shown in the launcher's list alongside the dynamic, catalog-driven entries — not via a catalog entry."
- [`002-tui-shell-dispatch-and-catalog.md`](../research/002-tui-shell-dispatch-and-catalog.md) → Decision Log, 2026-06-24: "Built-ins and catalog entries render as one flat, unified launcher list — not sectioned — with built-ins listed first, ahead of catalog entries. A catalog entry whose `viewID` collides with a reserved built-in `viewID` is a configuration error: the shell rejects/logs it rather than silently resolving to one or the other."

## Scope

- [ ] A small, fixed, compiled-in built-in app registry (e.g. the Markdown reader), separate from the dynamic catalog
- [ ] A single flat launcher list combining built-ins (listed first) and catalog-driven entries, with no sectioning or search (deferred per the cited decision)
- [ ] `viewID` collision detection: a catalog entry whose `viewID` matches a reserved built-in `viewID` is rejected/logged as a configuration error, never silently resolved

## Acceptance Criteria

- **AC-1**: Given no catalog apps and one built-in (the Markdown reader), the launcher shows exactly one entry, the built-in.
- **AC-2**: Given both built-ins and catalog entries, the launcher renders them as one unsectioned list with built-ins first.
- **AC-3**: Given a catalog entry whose `viewID` collides with a reserved built-in `viewID`, the shell rejects or logs the entry rather than dispatching to either view silently.

## Out of Scope

- Search/filter across the combined list — explicitly deferred per the cited decision, not built for v1.

## Constitution Compliance

| Principle | Status | Note |
| --- | --- | --- |
| I. Single-Owner, Minimal-Dependency Bias | PASS | A short, hardcoded built-in list avoids a sixth catalog interface type or a dynamic-discovery mechanism for something that ships with the binary. |
| II. Compile-Time-Only Extensibility | PASS | Built-ins dispatch through the same compile-time `ViewFactory` registry as catalog-driven embedded views — no separate runtime mechanism. |
| III. Catalog-Driven Discovery | N/A | Built-ins are explicitly *not* catalog entries — this item's whole point is the registry that exists alongside the catalog, not within it. |
| IV. Unified Dispatch Core / Catalog Schema | PASS | `viewID` collision handling directly enforces the schema's compile-time-registry constraint described in Principle II/IV. |
| V. Glow-Derived UX Convention | N/A | Launcher list presentation, not an individual app's screen convention. |
| VI. Repo Boundary | PASS | Built-in registry and launcher both live in this repo, alongside every other shell-internal piece. |
| VII. Secure-by-Default, Least Privilege | N/A | No credential or auth surface. |
| VIII. Test-First Development | PASS | Collision rejection and list-ordering behavior are both unit-testable before any rendering code exists. |

## Dependencies

- None — this is the entry point every other embedded view (built-in or catalog-driven) is reached through.
