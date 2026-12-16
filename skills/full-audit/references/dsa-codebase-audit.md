# DSA & Complexity Audit

Read-only inspection of data structures, state representation, control flow, and ownership boundaries. Do not edit files, run tests, or modify git state. Reject style-only edits, speculative future requirements, and cosmetic line cuts. Keep plain local code when clear.

## Scope & Execution
1. Inventory subsystems (id, boundaries, files, call sites). If `< 10` source files, treat repo as 1 subsystem. No catch-all buckets.
2. Multi-agent: 1 read-only subagent per subsystem. Single-agent: review sequentially.
3. Propose at most 2 high-leverage simplifications per subsystem, or `skip`.

## Targets
- Scattered booleans/nullables allowing illegal states -> state machine or discriminated union
- Repeated shape assumptions across modules -> canonical shared type
- Duplicated branching -> map, lookup table, registry, or command pattern
- Split/unclear ownership across files -> explicit module boundary
- Repeated scans/lookups on raw collections -> indexed map or set
- Async/concurrency paths prone to stale state or races

## Validation & Output
Verify every finding against real source lines; deduplicate cross-cutting patterns; reject complexity shifts; ensure every subsystem has a recommendation or skip; rank by impact, confidence, blast radius, and dependency order.

Format:
- **Summary**: subsystems audited, recommendations count, skips count, primary themes.
- **Ranked table**: `Priority | Subsystem | Recommendation | Files:lines | Risk | Confidence (high/med/low)`
- **Details** per item: Location (`file:lines`), Problem, Proposed Model, Scope, Risks & Verification.
- **Skips**: `<subsystem>: <1-sentence reason>`
