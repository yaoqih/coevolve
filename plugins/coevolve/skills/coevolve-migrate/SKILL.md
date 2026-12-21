---
name: coevolve-migrate
description: Apply selected, reviewable Coevolve improvements to an existing project while preserving its conventions. Use after a diagnosis or when the user names specific collaboration changes they want to adopt.
---

# Migrate selected project improvements

1. Use an existing diagnosis if available. Otherwise inspect the requested scope and identify concrete evidence before proposing a change.
2. Derive scope from the user's explicit request and the current diagnosis. If the user authorized applying the diagnosed low-risk recommendations, implement the clear, reversible changes without an extra confirmation turn.
3. If the user asked only for a migration proposal, show a proposed patch or plan without applying it.
4. Inspect the exact files to be changed, including nested `AGENTS.md` files and relevant project policy.
5. Make the smallest targeted update that addresses the selected friction. Preserve unrelated conventions, commands, and project structure.
6. Ask only when existing instructions conflict, several paths depend on a human value choice, or the action has high or hard-to-reverse consequences. Explain the specific unresolved choice.
7. Show the changed files and summarize expected value, evidence, verification, and remaining uncertainty.

Do not change permissions, production behavior, release automation, or external integrations as part of a generic collaboration migration. Do not bulk-rewrite documentation or delete project assets.
