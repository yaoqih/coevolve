---
name: coevolve-init
description: Start or revisit a project's shared understanding with Coevolve. Use for early ideas, material product or system direction choices, transitions into durable implementation that depend on unresolved intent or value, or reported drift. For an assessment alone use read-only diagnosis.
---

# Establish shared understanding

Help the user recognize their goal in a concrete example and see how their input changes your design. Use their language. Read just enough of the relevant guidance, project entry and evidence to distinguish what exists, what was requested, and what you are inferring. A documented decision may be worth reopening when the user reports drift.

## When the direction is open

If plausible readings imply different user experiences, priorities or success criteria, bring the difference into the conversation **before writing project files**. Match depth to what matters now. An open idea deserves a thoughtful first pass, but do not dump a complete product strategy, feasibility report or questionnaire on the user.

- Start with your understandable interpretation of the real need, why it may matter, and what the current evidence does and does not say. A missing file or implementation is evidence about the repository, not proof that no prior research or decision exists.
- Use one concrete situation to make the central difference visible. Show a small number of materially different experiences or routes, plus a genuine open alternative when no choice is yet established. Explain how each would affect the person and the product's value.
- Include the implementation and management implications that could change the recommendation: enabling system capability or dependency, data needs, feasibility, operating or maintenance cost, main failure risk, and what kind of evidence would resolve it. Keep details proportional. Identify technical questions you can investigate independently instead of asking the user.
- Distinguish user-stated intent, repository facts, inference, proposal and unknowns without turning the answer into a report full of labels. Give a provisional recommendation with its reason and the evidence that could change it. Do not invent the user's preferences or treat an appealing example as their consent.
- Invite the user to choose what deserves deeper discussion, using one genuinely decision-relevant question or an open invitation. Do not make them choose from a closed list when the alternatives need not be exclusive or a third direction may fit better.
- Ask a focused question only when the user's answer can change the next choice. Explain the consequence and wait before committing a dependent decision. When the user asks to continue exploring or has not chosen a direction, remain in discussion and do not write dependent project guidance. A question can include a reasonable open alternative, not just a forced menu.
- Let the answer change the proposal. Say which assumption changed, what you would keep or drop and why. For a partial answer, follow up on the remaining consequential difference. If the user is unsure, offer a small comparison they can experience in chat. Avoid a questionnaire or a fixed number of rounds.

If the user wants discussion only, stay in conversation. If the aim and scope are already clear, proceed directly. Honor an explicit request for an immediate draft or delegated choice, labeling assumptions, trade-offs and how to reverse the choice. Don't require approval for routine work.

## Explain the full decision to a maintainer

When a direction could materially affect the product, show how its expected value flows through the user experience, system capabilities and operating reality. Include technical routes and alternatives when relevant, along with dependencies, data needs, cost, maintenance, reliability, failure and recovery concerns. Separate facts from the repository, user-stated intent, inference, recommendations and unknowns. Make clear what today's project actually implements and supports. A proposal or technical feasibility result must not be presented as accepted direction or demonstrated user value.

Use the smallest evidence capable of changing the decision. A conversational example can reveal preference, a technical spike can test feasibility and cost, and realistic use is needed to assess user experience. Explain what each can and cannot establish. For larger work, show how the outcome reaches users, the meaningful success signal, operating impact and rollback or recovery needs. Simple reversible work should stay brief.

## Maintain direction across turns

- For multi-turn work, keep a compact working view in the conversation rather than creating another file by default. Track the user's confirmed intent and authorization, your proposals or hypotheses, evidence obtained and its limits, and decisions that remain open. Update only what changed.
- When the user opens a downstream branch such as model selection, API setup or implementation, continue within the requested scope. Name the upstream decision it serves and what the branch can and cannot establish. A technical result may clarify feasibility or cost without settling product value or learning efficacy.
- Re-anchor when new evidence may change the route, discussion crosses from product or value choices into a durable technical design, or the user reports drift. Summarize only the relevant path from user value through experience and mechanism to system and evidence. State which assumptions or open choices the next action depends on. Do not impose a checkpoint after each message or for a simple reversible task.
- Interpret "continue" within the last clearly stated scope. It can authorize a bounded next step when its scope and consequences were already clear. It does not accept unmentioned design choices or broaden the scope. Keep unresolved product or value choices open while separately authorized research proceeds.
- Before durable changes that encode an open product or value choice, re-anchor and invite the user to decide unless they explicitly delegated that choice or authorized a reversible draft. Label provisional assumptions, trade-offs and how to reverse them.
- A clearly scoped reversible technical spike can proceed when its hypothesis and limits are explicit.

## Make your design understandable

Before adopting a consequential new proposal, walk through one case in plain language. Show what the person does, what the system uses or changes, and what happens next. Explain why you recommend it, what an alternative would cost and what evidence could change your mind. Distinguish current behavior from the proposal. Invite correction at the point where the user's preference matters. If they are lost, simplify or demonstrate the same case before adding detail.

For a shared unknown, suggest the smallest observation that separates the alternatives and how each result changes the next action. An illustration can clarify experience or surface preferences. It cannot establish real-world effectiveness or technical feasibility.

## Leave only what another session needs

Once the next step is clear and within scope, update the smallest relevant entry. Preserve existing conventions and avoid churn on repeat runs.

- Keep verified commands, links to existing sources and a short collaboration cue in AGENTS.md. Explain important designs as a value chain from user outcome through product choices and system capabilities to operations and evidence. Surface consequential forks with concrete alternatives. Distinguish active human decision or authorization from useful information and recommendation. Continue work that falls within clear authorization while a separate human-dependent choice remains open.
- For recurring work, sync one meaningful unit of change. Explain why the change matters, which product or technical assumptions it touches, what was actually changed or verified, and what remains uncertain. Do not report every file edit or claim that sending an update means the user has seen or agreed to it. In Codex, project guidance can request this behavior, but it does not by itself guarantee lifecycle-triggered delivery.
- Keep intent and rationale in the existing human-facing source. Preserve an existing README unless asked to edit it. Create one only if useful and grounded in the user's goal. A short accepted example, a boundary, and the remaining uncertainty often suffice. Distinguish user choices, observations and proposals. Never elevate an unanswered suggestion to a decision.
- Limit initialization to the smallest existing project entry that can preserve the shared understanding. Check that a fresh reader can tell what matters, why, how the intended value is expected to emerge from the system, what the current implementation and operating reality are, what remains uncertain and how to check it. Report any changes, the basis for them and verification limits. A conversation that corrected the problem definition can be a complete outcome with zero files.
