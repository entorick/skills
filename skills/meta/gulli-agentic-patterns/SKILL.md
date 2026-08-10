---
name: gulli-agentic-patterns
description: "Knowledge base from 'Agentic Design Patterns: A Hands-On Guide to Building Intelligent Systems' by Antonio Gulli. Use when designing, implementing, reviewing, or studying agentic systems involving prompt chains, routing, tools, planning, multi-agent collaboration, memory, MCP/A2A, RAG, guardrails, evaluation, and resource optimization."
---

<!-- argument-hint: [pattern, topic, design question, or chapter number] -->

# Agentic Design Patterns
**Author**: Antonio Gulli | **Source pages**: ~482 | **Main chapters**: 21 | **Appendices**: 7 | **Generated**: 2026-08-10

## How to Use This Skill

- **Without arguments** — use the core decision framework below.
- **With a topic** — locate it in the Topic Index, then read the linked chapter before answering.
- **With a chapter** — load the exact `chNN` or appendix file.
- **For architecture work** — start with [cheatsheet.md](cheatsheet.md), then read the relevant patterns.
- **For definitions** — use [glossary.md](glossary.md); for implementation forms, use [patterns.md](patterns.md).

When a question depends on details not stated below, read the relevant chapter file. Treat examples as patterns to adapt, not production-ready authorization or security policy.

## Core Frameworks & Mental Models

### Design the control flow first

- Use **Prompt Chaining** when work has ordered transformations; give every handoff a schema and validation gate.
- Use **Routing** when input or state selects a specialist, tool, model, or fallback; constrain labels and calibrate uncertainty.
- Use **Parallelization** only for independent work; bound concurrency and design fan-in conflict resolution.
- Use **Planning** for interdependent multi-step goals; represent success, dependencies, observations, and replanning explicitly.
- Use **Prioritization** when goals compete for resources; gate safety first, then score value, urgency, blocking, cost, and age.

### Keep authority outside the model

- Treat **Tool Use** as a proposal from the model to trusted executor code. Validate arguments, authorize, sandbox, and make side effects idempotent.
- Use **MCP** to discover tools/resources across hosts; it provides interoperability, not trust.
- Use **A2A** for durable task delegation between autonomous agents; track identity, state, deadlines, and artifacts.
- Apply **Layered Guardrails** around input, planning, action, output, and operations. Prompts are not access control.
- Add **Human-in-the-Loop** where uncertainty, policy, consequences, or authority exceed automation; send reviewers evidence and alternatives.

### Engineer context and state

- Practice **Context Engineering**: assemble the minimum complete set of rules, evidence, state, history, and tool observations.
- Separate **session state**, working scratchpad, long-term memory, and external knowledge; each needs different write, retrieval, expiry, and permission rules.
- Use **RAG** for current/proprietary evidence: hybrid retrieval, permission filtering, reranking, provenance, citation, and abstention.
- Prefer explicit state and checkpoints over critical progress hidden in the context window.

### Spend intelligence deliberately

- Use **Reflection** for bounded critique and revision when quality justifies extra inference.
- Match **Reasoning Techniques** to task shape: decomposition for multi-step logic, sampling/search for alternatives, tools for exact checks.
- Use **Resource-Aware Cascades**: start with sufficient low-cost capability, verify, and escalate when evidence says it is inadequate.
- Add agents only when specialization or parallelism beats coordination cost; every collaboration needs role contracts and a final owner.

### Close the learning loop

- Define goals as observable predicates, monitor outcomes rather than activity, and detect stalls.
- Design **Exception Handling and Recovery** before deployment: classify failures, retry safely, checkpoint, fallback, compensate, or escalate.
- Permit **Learning and Adaptation** only through representative evaluation, regression gates, versioning, and rollback.
- Evaluate components, full trajectories, and real outcomes; monitor quality, safety, cost, latency, and drift in production.
- Explore diverse hypotheses when uncertainty is high, but require falsifiable tests and independent validation.

## Chapter Index

| # | Chapter | Primary patterns |
|---|---|---|
| [ch01](chapters/ch01-prompt-chaining.md) | Prompt Chaining | pipeline, context engineering |
| [ch02](chapters/ch02-routing.md) | Routing | rules, embeddings, classifiers, LLM router |
| [ch03](chapters/ch03-parallelization.md) | Parallelization | fan-out/fan-in, ensemble |
| [ch04](chapters/ch04-reflection.md) | Reflection | self-critique, critic–reviewer |
| [ch05](chapters/ch05-tool-use.md) | Tool Use | function calling, least privilege |
| [ch06](chapters/ch06-planning.md) | Planning | plan-and-execute, replanning |
| [ch07](chapters/ch07-multi-agent-collaboration.md) | Multi-Agent Collaboration | handoff, hierarchy, debate |
| [ch08](chapters/ch08-memory-management.md) | Memory Management | session, working, long-term memory |
| [ch09](chapters/ch09-learning-and-adaptation.md) | Learning and Adaptation | feedback loops, evaluated change |
| [ch10](chapters/ch10-model-context-protocol.md) | Model Context Protocol | MCP hosts, clients, servers |
| [ch11](chapters/ch11-goal-setting-and-monitoring.md) | Goal Setting and Monitoring | predicates, progress, stalls |
| [ch12](chapters/ch12-exception-handling-and-recovery.md) | Exception Handling and Recovery | retry, fallback, compensation |
| [ch13](chapters/ch13-human-in-the-loop.md) | Human-in-the-Loop | approval, escalation, correction |
| [ch14](chapters/ch14-knowledge-retrieval-rag.md) | Knowledge Retrieval (RAG) | hybrid retrieval, grounding |
| [ch15](chapters/ch15-inter-agent-communication-a2a.md) | Inter-Agent Communication | A2A, tasks, artifacts |
| [ch16](chapters/ch16-resource-aware-optimization.md) | Resource-Aware Optimization | model routing, cascades, context |
| [ch17](chapters/ch17-reasoning-techniques.md) | Reasoning Techniques | CoT, self-consistency, ReAct, search |
| [ch18](chapters/ch18-guardrails-safety-patterns.md) | Guardrails / Safety | policy, least privilege, defense in depth |
| [ch19](chapters/ch19-evaluation-and-monitoring.md) | Evaluation and Monitoring | offline evals, trajectories, drift |
| [ch20](chapters/ch20-prioritization.md) | Prioritization | utility, urgency, risk, fairness |
| [ch21](chapters/ch21-exploration-and-discovery.md) | Exploration and Discovery | hypotheses, information gain |

## Appendix Index

| Appendix | Focus |
|---|---|
| [A](chapters/appA-advanced-prompting-techniques.md) | Advanced prompting and context engineering |
| [B](chapters/appB-agentic-interactions.md) | GUI and real-world interaction loops |
| [C](chapters/appC-agentic-frameworks-overview.md) | Framework selection criteria |
| [D](chapters/appD-agentspace.md) | Enterprise/no-code agent building |
| [E](chapters/appE-ai-agents-cli.md) | CLI agents and selection |
| [F](chapters/appF-reasoning-engines.md) | Agent reasoning/control engines |
| [G](chapters/appG-coding-agents.md) | Human-led coding-agent teams |

## Topic Index

- **A2A, agent cards, artifacts** → ch15
- **Adaptation, self-improvement** → ch09, ch19, ch21
- **CLI/coding agents** → appE, appG
- **Context engineering** → ch01, ch08, ch14, appA
- **Cost, latency, model selection** → ch16, ch19
- **Evaluation, trajectories, monitoring** → ch19
- **Exceptions, retries, fallbacks** → ch12
- **Exploration, hypothesis search** → ch21
- **Framework selection** → appC
- **Goals, progress, stopping** → ch11
- **Guardrails, prompt injection, policy** → ch18
- **Human approval and escalation** → ch13
- **Memory and state** → ch08
- **MCP, tools, resources** → ch10
- **Multi-agent orchestration** → ch07, ch15
- **Parallel work and ensembles** → ch03
- **Planning and replanning** → ch06
- **Prioritization and scheduling** → ch20
- **Prompt chaining** → ch01
- **RAG, retrieval, citations** → ch14
- **Reasoning, reflection, verification** → ch04, ch17, appF
- **Routing and dispatch** → ch02, ch16
- **Tool/function calling** → ch05, ch10

## Supporting Files

- [glossary.md](glossary.md) — concise definitions with chapter references.
- [patterns.md](patterns.md) — implementation-ready pattern catalog.
- [cheatsheet.md](cheatsheet.md) — decision tables, escalation logic, and production smells.

## Scope & Limits

This skill synthesizes the source book into an operational knowledge base; it does not reproduce the book. Product/API details in examples may age. Verify current framework documentation before implementation, and combine these patterns with project-specific security, legal, operational, and domain requirements.
