# Quickstart: Validate the `specs/features/` list

Validation scenarios proving this feature's Success Criteria (`spec.md`)
hold, once `specs/features/TEMPLATE.md` and the seven feature items exist
and `roadmap.md` §1 has been updated. No build step or runtime is
involved — every check below is a filesystem/grep check against the
repo's own Markdown.

## Prerequisites

- `specs/features/TEMPLATE.md` exists.
- `specs/features/00N-*.md` exists for each of the seven `roadmap.md` §1
  capabilities.
- `specs/research/roadmap.md` has been updated with feature-item links.

## SC-001 — one feature item per roadmap capability

```bash
ls specs/features/*.md | grep -v TEMPLATE.md | wc -l
# Expected: 7
```

## SC-002 — every feature item cites a real Decision Log entry

```bash
for f in specs/features/*.md; do
  [ "$(basename "$f")" = "TEMPLATE.md" ] && continue
  grep -q "## Source" "$f" || { echo "MISSING Source section: $f"; exit 1; }
done
echo "All feature items have a Source section"
```

Then, for each `## Source` citation (a research-doc filename + Decision
Log date), manually or via script confirm the cited date string actually
appears in that research doc's `## Decision Log` section:

```bash
# example for one item citing 002-tui-shell-dispatch-and-catalog.md's 2026-06-24 entries
grep -A2 "## Decision Log" specs/research/002-tui-shell-dispatch-and-catalog.md | grep -q "2026-06-24" \
  && echo "citation resolves" || echo "BROKEN CITATION"
```

## SC-003 — no feature item sources `005`

```bash
grep -l "005-tui-shell-repo-boundary-and-naming" specs/features/*.md
# Expected: no output (empty)
```

## SC-004 — no orphaned roadmap bullets in §1

```bash
# Each bullet's link is on a continuation line, not its first line — join
# each bullet block before checking, or a per-line grep false-positives on
# every bullet's title line.
awk '/^## 1\./{flag=1} /^## 2\./{flag=0} flag' specs/research/roadmap.md \
  | awk 'BEGIN{block=""} /^- \[/{if(block!="") print block; block=$0; next} /^$/{next} {block=block" "$0} END{if(block!="") print block}' \
  | grep -v 'specs/features/' \
  && echo "ORPHANED BULLET FOUND" || echo "All §1 bullets link to a feature item"
```

## Expected outcome

All four checks above pass with no `MISSING`/`BROKEN`/`ORPHANED` output —
this is the full definition of "done" for this feature; no implementation
code, server, or test runner is involved.
