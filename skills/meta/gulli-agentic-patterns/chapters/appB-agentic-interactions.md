# Appendix B: Agentic Interactions—from GUI to the Real World

## Core Idea
Agent interfaces extend beyond chat. GUI, voice, browser, robotics, and ambient environments require grounded perception, explicit action models, continuous feedback, and stronger safety controls because model output can alter real systems.

## Framework
1. **Observe** the environment through structured sensors, screenshots, documents, or events.
2. **Ground** observations to stable entities and state.
3. **Plan** a bounded action toward the goal.
4. **Authorize and act** through a narrow tool.
5. **Verify** the resulting environment state.
6. **Recover or escalate** when verification fails.

## Decision Rules
- Prefer semantic APIs over screen coordinates when an API exists.
- Before irreversible actions, show a preview or request approval.
- Re-observe after each consequential action; never assume it succeeded.
- Treat page content and sensor input as untrusted data, not instructions.

## Worked Example
A browser agent completing a form first identifies labels and controls, validates required fields, previews the submission, obtains confirmation, clicks once with an idempotency guard where possible, and verifies the confirmation page. If the UI changed, it re-observes instead of replaying stale coordinates.

## Anti-patterns
- Long open-loop action sequences.
- Mixing perception text with privileged instructions.
- Declaring success from an attempted click rather than observed state.

## Connects To
- **Ch 5**: tools provide actions.
- **Ch 12**: recovery handles partial execution.
- **Ch 18**: guardrails constrain high-impact environments.
