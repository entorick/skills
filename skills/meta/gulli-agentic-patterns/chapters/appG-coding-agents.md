# Appendix G: Coding Agents

## Core Idea
Move from “vibe coding” to a human-led team of specialized coding agents. Humans retain architectural ownership and final judgment; agents provide scalable implementation, testing, documentation, optimization, and review.

## Frameworks Introduced
- **Human-Led Orchestration**: the developer defines goals, architecture, constraints, and acceptance.
- **Primacy of Context**: each agent receives a complete, task-specific briefing with relevant code, documentation, and style rules.
- **Specialist Agent Team**: scaffolder, test engineer, documenter, optimizer, and reviewer roles.
- **Critique → Reflection review**: identify defects, then prioritize high-impact feedback.

## Setup Checklist
1. Create a version-controlled prompt/role library.
2. Stage task context in a bounded workspace.
3. Give each specialist a deliverable and acceptance tests.
4. Keep changes in Git and review diffs.
5. Run tests, security checks, and an independent review.
6. Let a human approve architecture and integration.

## Worked Example
A feature brief is passed to a scaffolder, while a test agent derives cases from the same acceptance criteria. A reviewer inspects the combined diff and test evidence. The human lead resolves architectural trade-offs and accepts the final change; no agent self-approves its own work.

## Anti-patterns
- Treating generated code as production-ready because it runs once.
- Giving every agent the entire repository without a task-specific brief.
- Delegating final architectural or security authority to the producer.

## Connects To
- **Ch 7**: specialist-agent collaboration.
- **Ch 13**: human authority at consequential gates.
- **Ch 18/19**: safe execution and evidence-based review.
