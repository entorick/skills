# Appendix F: Under the Hood—Agents' Reasoning Engines

## Core Idea
An agent's “reasoning engine” is a control loop around a language model: construct context, choose a next action, call tools, observe results, update state, and decide whether to continue. Capability comes from the loop and environment as much as from the base model.

## Control Loop
```text
goal + policy + state
        ↓
context construction → model decision → validated action
        ↑                                  ↓
memory/checkpoint ← state update ← tool observation
        ↓
goal, budget, safety, and stop checks
```

## Design Levers
- **Context**: instructions, evidence, memory, tool schemas, and current state.
- **Policy**: allowed actions, planning/reasoning strategy, and escalation rules.
- **Inference**: model tier, reasoning effort, sampling, and candidate search.
- **Environment**: tools, sandboxes, APIs, and other agents.
- **Control**: timeouts, budgets, stop predicates, verification, and recovery.

## Decision Rules
- Use deterministic code for invariants and calculations.
- Use model reasoning for ambiguous decomposition and language decisions.
- Externalize state required for recovery or audit.
- Stop on goal evidence, not on the model's confidence alone.

## Anti-patterns
- Equating fluent rationale with correct state transition.
- Hiding the entire loop inside one unconstrained call.
- Keeping critical progress only in context-window text.

## Connects To
- **Ch 6/11**: planning and goal control.
- **Ch 17**: inference strategies.
- **Ch 19**: trajectory evaluation makes the engine observable.
