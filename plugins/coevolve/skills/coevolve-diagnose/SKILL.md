---
name: coevolve-diagnose
description: Read-only assessment of a project's human-AI collaboration context, unknowns, evidence, repeated work, and maintenance cost. Use when asked to diagnose or assess a repository before changing its workflow or guidance.
---

# Diagnose a project

This skill is read-only. Do not edit, generate, delete, or reformat project files during diagnosis.

1. Identify the current project goal and any human-provided value or constraint. If none is provided, perform a bounded overview and clearly mark what intent remains unknown.
2. Read the smallest relevant set of files. Select dimensions from `references/diagnostic-framework.md` according to the task. Inspect representative project evidence and available ways to verify it. Do not scan a large repository exhaustively without a reason.
3. Trace the current goal to its product experience, enabling system capabilities, implementation and operating realities, and observable outcomes. Map findings to what the human knows, what the AI can reliably discover, and what both need to learn from the real world. Look for repeated explanations, corrections, rework, and context-recovery costs when evidence is available.
4. Look for missing decisions by tracing a dependency or imagining failure despite local success. Explain any consequential gap, the affected choice and what can wait. Label AI-discovered risks as hypotheses. Offer an evidence-based reframe or an alternative possibility. For a consequential unknown, propose the smallest useful check, its cost and what each outcome would change. Surface any costly investigation for a decision before undertaking it.
5. Ground every finding in a file, command, or observed result. Label facts, inferences, assumptions, and unknowns. Do not infer project values from code alone.
6. Return the report format in `references/diagnostic-framework.md`, including inspected scope and limitations. Distinguish as-built behavior from intended behavior, recommendations and hypotheses. Omit sections that have no useful finding. Present the next action as a choice when the evidence supports multiple paths.

Do not score project maturity by counts of docs, rules, tests, skills, hooks, or agents. Do not recommend adding a mechanism unless its expected reduction in cost or risk is clear.
