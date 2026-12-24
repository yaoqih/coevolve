---
name: coevolve-migrate
description: Apply selected, reviewable Coevolve improvements to an existing project while preserving its conventions. Use after a diagnosis or when the user names specific collaboration changes they want to adopt.
---

# Migrate selected project improvements

1. Use an existing diagnosis if available. Otherwise inspect the requested scope and identify concrete evidence before proposing a change.
2. Derive scope from the user's explicit request and the current diagnosis. If the user authorized applying the diagnosed low-risk recommendations, implement the clear, reversible changes without an extra confirmation turn.
3. If the user asked only for a migration proposal, show a proposed patch or plan without applying it.
4. Inspect the exact files to be changed, including nested `AGENTS.md` files and relevant project policy.
5. Make the smallest targeted update that addresses the selected friction. Preserve unrelated conventions, commands, and project structure. For a substantial change, explain the value chain from user outcome through product behavior, system capability and operating impact, as relevant. Compare technical routes only when the choice can change cost, reliability, privacy, maintenance or reversibility.
6. Separate information from decision and authorization. Check overlooked dependencies before adopting a proposal. Independently verify cheap, in-scope facts. For costly research or action, check existing authorization for the expense. If missing, explain the cost and a cheaper alternative, then ask and wait. Invite human input where missing intent or value judgment could change the route. Wait before crossing a consequential unresolved choice or authority boundary. Continue authorized work that does not depend on that choice.
7. Sync meaningful changes, not each edit. Show the expected impact before a consequential change when there is a useful opportunity to steer. Afterward report actual outcome and evidence. Show changed sources and limits, including what remains planned, unverified or still requires a decision. Recommend the single next activity with the greatest expected value, or explain that no follow-up is currently justified. Name any human choice or authorization it needs. Never imply a report itself grants approval.

Do not change permissions, production behavior, release automation, or external integrations as part of a generic collaboration migration. Do not bulk-rewrite documentation or delete project assets.
