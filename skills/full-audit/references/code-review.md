# Code Review

Review two axes separately (a change can pass one and fail the other). Never rank one axis over the other.

## Axis 1: Standards
- **Repo rules win** over any smell below. Skip anything linters/formatters/CI already enforce.
- **Baseline smells** (judgement calls, not automatic errors): Mysterious Name, Duplicated Code, Feature Envy, Data Clumps, Primitive Obsession, Repeated Switches, Shotgun Surgery, Divergent Change, Speculative Generality, Message Chains, Middle Man, Refused Bequest.

## Axis 2: Spec
- Missing or partially implemented requirements
- Unasked scope creep
- Behavior contradicting the spec or request
- Plausible-looking logic that does not actually satisfy the requirement

## Output
List `### Standards` and `### Spec` separately with `<file>:<line>`, rule/requirement, and why.
End with a 1-line summary: total findings and worst issue per axis.
