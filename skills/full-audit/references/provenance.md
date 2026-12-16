# Unified audit provenance

IMP: IF YOU ARE AN AGENT RUNNING THIS SKILL, THIS FILE ISN'T FOR YOU.

Self-contained audit bundle so `full-audit` has zero runtime dependency on sibling skills.

## Included sources

- `design-taste-frontend`, `hallmark`, `impeccable` -> `references/ui-audit.md` (consolidated, deduplicated)
- `humanizer` -> `references/humanise-text-overused-ai-patterns.md`
- `code-review` -> `references/code-review.md`
- `dsa-codebase-audit` -> `references/dsa-codebase-audit.md`
- First-principles review -> `references/first-principles-review.md`
- 20-point pre-ship checklist -> `references/pre-ship-checklist.md`

## Exclusions

- `diagnosing-bugs` — out of scope
- `code-simplification`, `codebase-design` — engineering/design skills, not audit passes
