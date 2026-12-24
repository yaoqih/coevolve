---
name: coevolve-brief
description: Restore a maintainer's understanding of a project's current direction, recent meaningful changes, evidence, unknowns, and decisions. Use when someone has been away from a project or asks what changed and where attention is needed.
---

# Brief the project

Give the maintainer a short, source-backed view of the project's current state. Optimize for recoverable understanding and meaningful attention, not a transcript or commit-by-commit report.

1. Establish the time window or baseline from the user's request. If absent, use recent project changes and state the inspected range.
2. Read the project intent and context entry points, then inspect relevant Git changes, Issues or work records, decisions, evaluations, experiments, and runtime feedback that are available.
3. Summarize the maintainer's decision-level view: current purpose and stage, how the product or service is expected to create value, the major capabilities and system boundaries that enable it, meaningful implementation or operating changes, actual outcomes, evidence and its limits, important trade-offs and unresolved assumptions, and items where human judgment changes the choice.
4. Link each material claim to a source such as a file, commit, issue, experiment, metric, or command output. Label inference and uncertainty. Trace the most important open dependency to the choice it affects. Flag an overlooked risk or opportunity as a hypothesis with its basis, when to revisit and what could resolve it. Distinguish work ready to proceed from questions for discussion or experiment.
5. Explain what was not observable, such as user impact when runtime data is unavailable. Do not treat merged code or passing tests as evidence of product value by themselves.

Use this structure when it helps:

```markdown
## Direction and value
## Product and system overview
## Meaningful changes and operating impact
## Evidence and new understanding
## Risks, unknowns, alternatives, and trade-offs
## Decisions or attention
## Sources and limits
```

Keep this to a useful overview and link to deeper source material. Mention architecture, data flow, dependency, cost, reliability, privacy or recovery only when the task and available evidence make them relevant. Separate implemented behavior from planned design, and distinguish observation from inference or recommendation. If the user may not know an important technical choice, explain what changes for the product and why before expanding into implementation detail. Treat value as unproven when only code or unit tests are available.

Omit empty sections. When there are no meaningful changes in the inspected range, say so and list the sources checked.

Conclude with the single next activity most worth doing now, based on the goal, dependencies, evidence and cost, and briefly explain why. Name any human decision or authorization it needs. If no worthwhile next step is clear, say the project can wait or the review is complete. A recommendation does not authorize action.
