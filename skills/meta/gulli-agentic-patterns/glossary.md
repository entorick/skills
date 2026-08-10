# Glossary

**A2A (Agent-to-Agent)** — protocol style for capability discovery, durable task delegation, status, messages, and artifacts between independent agents (Ch 15).

**Agent** — a goal-directed system that uses a model inside a control loop with state, tools, observations, and stopping rules (App F).

**Agent card** — machine-readable description of a remote agent's identity, capabilities, endpoint, and interaction modes (Ch 15).

**Artifact** — structured output or file produced by a delegated task (Ch 15).

**Checkpoint** — durable record of validated workflow state used for resume and recovery (Ch 12).

**Context engineering** — constructing the complete informational environment supplied to a model: rules, evidence, history, state, and tool results (Ch 1, App A).

**Critic–reviewer** — a role that evaluates a producer's work against explicit criteria and returns prioritized defects (Ch 4, Ch 7).

**Embedding** — vector representation used for semantic similarity and retrieval/routing (Ch 2, Ch 14).

**Evaluation gate** — measurable conditions that a candidate or release must satisfy before promotion (Ch 9, Ch 19).

**Exploration–exploitation** — trade-off between learning about alternatives and using the current best option (Ch 21).

**Fallback** — alternate tool, model, route, or degraded behavior used when the preferred path cannot succeed (Ch 2, Ch 12).

**Fan-out / fan-in** — dispatch independent work concurrently and reconcile results at a join barrier (Ch 3).

**Goal predicate** — observable test that determines whether the desired state has been reached (Ch 11).

**Guardrail** — enforceable control around input, planning, action, output, or operation (Ch 18).

**HITL (Human-in-the-Loop)** — engineered human judgment at risk, uncertainty, policy, or authority boundaries (Ch 13).

**Idempotency key** — identifier that prevents retries from repeating the same side effect (Ch 5, Ch 12).

**Long-term memory** — governed durable information recalled across sessions (Ch 8).

**MCP (Model Context Protocol)** — protocol for discovering and using tools, resources, and prompts exposed by capability servers (Ch 10).

**Model routing** — choosing a model tier from complexity, risk, latency, and budget (Ch 16).

**Prompt chaining** — sequential pipeline where each focused stage consumes a previous stage's validated output (Ch 1).

**Prompt injection** — untrusted content attempting to override instructions, invoke authority, or exfiltrate information (Ch 18).

**Provenance** — source, version, location, date, and permission metadata attached to evidence or state (Ch 8, Ch 14).

**RAG (Retrieval-Augmented Generation)** — retrieval of external evidence to ground model generation (Ch 14).

**ReAct** — interleaving decisions with tool actions and observations (Ch 17).

**Reflection** — bounded critique-and-revision process applied to an initial result (Ch 4).

**Reranking** — scoring retrieved candidates with a stronger relevance model before context construction (Ch 14).

**Route** — named destination selected by deterministic, embedding, classifier, or LLM logic (Ch 2).

**Session state** — transient conversation/task data required during one run or interaction (Ch 8).

**Trajectory** — ordered sequence of model calls, plans, tool actions, observations, retries, and handoffs (Ch 19).

**Tool/function calling** — structured model request for trusted application code to execute an operation (Ch 5).
