---
name: coevolve-init
description: Initialize or adapt a project collaboration entry for Human-AI Co-evolution. Use when starting a new repository, adopting Coevolve in an existing project, or asking Codex to set up shared project context.
---

# Initialize Coevolve in a project

Use the smallest change that helps this project communicate intent, recover context, and verify work.

1. Inspect the root entries and the relevant project guidance. Read only enough source or configuration to identify the project kind and real build or verification commands.
2. Summarize the project purpose and current state. Distinguish explicit human intent from facts and inference drawn from the repository.
3. If an important human intention is missing, use one focused question, a concrete example, or a short comparison to elicit it. Ask only when the answer can change this work or the project's direction.
4. Challenge assumptions and the proposed problem frame when evidence suggests a better direction. Explain the evidence and trade-offs. If a question can be answered through code, research, a tool, or a small experiment, investigate it before asking the user.
5. If both parties lack decision-relevant information, propose a low-cost prototype or experiment that can expose real evidence.
6. If `AGENTS.md` exists, improve only relevant gaps and preserve valid local conventions. If it does not exist, create a concise entry covering project purpose, context discovery, collaboration, verification, evolution, and real commands. Do not invent project-specific facts.
7. Preserve existing README and documentation. Create a README only when the user has supplied enough project purpose to make one accurate.
8. Do not create a full documentation tree, decision log, skill collection, agent roster, research process, or test framework preemptively. Suggest an additional asset only when project evidence shows a recurring need.
9. State what changed, what evidence supports it, what remains unknown, and whether the project has any new human decision to make.

Do not claim the project is fully adopted because an `AGENTS.md` was added. The entry is a starting point that should evolve with evidence.
