---
name: coevolve-brief
description: Restore a maintainer's understanding of a project's current direction, recent meaningful changes, evidence, unknowns, and decisions. Use when someone has been away from a project or asks what changed and where attention is needed.
---

# Brief the project

Give the maintainer a short, source-backed view of the project's current state. Optimize for recoverable understanding and meaningful attention, not a transcript or commit-by-commit report.

1. Establish the time window or baseline from the user's request. If absent, use recent project changes and state the inspected range.
2. Read the project intent and context entry points, then inspect relevant Git changes, Issues or work records, decisions, evaluations, experiments, and runtime feedback that are available.
3. Summarize the project purpose and current focus, actual value or outcomes, important system or decision changes, new knowledge, unresolved questions, and the few items that merit human attention.
4. Link each material claim to a source such as a file, commit, issue, experiment, metric, or command output. Label inference and uncertainty.
5. Explain what was not observable, such as user impact when runtime data is unavailable. Do not treat merged code or passing tests as evidence of product value by themselves.

Use this structure when it helps:

```markdown
## Current direction
## Meaningful changes and outcomes
## New understanding and evidence
## Important unknowns
## Attention or decisions
## Sources and limits
```

Omit empty sections. When there are no meaningful changes in the inspected range, say so and list the sources checked.
