---
name: full-audit
description: Self-contained audit for code, UI, prose, architecture, and pre-ship polish. Use when reviewing or cleaning up agent-written work or auditing a repo.
---

# full-audit

Self-contained audit. Reads only local `references/` files; never calls sibling skills.

## Routing (load only what matches)

Read ONLY the reference file(s) needed for the request. Load all (except `references/provenance.md`) only when asked for `full audit` or `all`:

- **Self-review / cleanup / code review** (agent reviewing its own work or a diff): `references/code-review.md` + `references/first-principles-review.md`
- **Architecture / complexity / state**: `references/dsa-codebase-audit.md` + `references/first-principles-review.md`
- **UI / design / anti-slop**: `references/ui-audit.md`
- **Pre-ship web check**: `references/pre-ship-checklist.md`
- **Prose / docs / copy**: `references/humanise-text-overused-ai-patterns.md`

## Workflow

1. **Target**: Use the given path or `git diff` / recently changed files. If none given, scan likely roots (`src/`, `ui/`, `components/`, `pages/`, `styles/`, `docs/`, `README.md`, `AGENTS.md`); ask user to confirm only if scope is broad or ambiguous.
2. **Execute**:
   - Multi-agent host: run independent audit lanes in parallel, then merge.
   - Single-agent host: run matching checks sequentially.
   - Evidence only: cite `<file>:<line>` for every finding. Skip anything already enforced by linters/tooling.
   - If the code/work is already solid, leave it alone.
3. **Act or report**:
   - **Cleanup / self-review mode**: fix clear issues directly, tag non-trivial logic/security/state fixes `[risk]`, and summarize changes.
   - **Audit / report mode**: output findings without editing files.

## Report format

Use a reference file's own format when it specifies one (e.g., `code-review.md` separates Standards vs. Spec; `dsa-codebase-audit.md` uses ranked recommendations). Otherwise group by lane:

```markdown
# full-audit findings
Files: <list> | Scope: <lanes>

## <Lane>
- [critical | major | minor] <Check> — <file>:<line>
  - Issue: <concise finding>
  - Fix: <actionable change> [risk: <if non-trivial logic/security/state>]
```

For full-repo audits, write the report to `docs/full_audit_findings.md` (or `full_audit_findings.md` if `docs/` does not exist) and notify the user. For targeted self-review or cleanup, reply inline.
