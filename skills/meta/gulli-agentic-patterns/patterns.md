# Pattern Catalog

## Prompt Chaining
**When to use**: ordered transformations with inspectable intermediate results.
**How**: isolate responsibilities; define schemas; validate handoffs; retry the failed stage.
**Trade-offs**: reliable and debuggable, but adds calls and latency.

## Routing
**When to use**: different inputs need different tools, models, agents, or recovery paths.
**How**: define an allowlisted route set, choose the cheapest reliable router, calibrate confidence, and add a fallback.
**Trade-offs**: adaptive control flow, but misrouting becomes a new failure mode.

## Parallel Fan-out / Fan-in
**When to use**: work items are independent and benefit from lower wall-clock time or wider coverage.
**How**: bound concurrency, standardize outputs, set branch timeouts, and reconcile at a join.
**Trade-offs**: faster/ broader, but consumes capacity and needs conflict resolution.

## Reflection
**When to use**: output quality matters more than minimum cost/latency.
**How**: produce, critique against a rubric, revise required defects, stop by score or iteration cap.
**Trade-offs**: improves polish and correctness, but correlated critics can reinforce mistakes.

## Tool Use
**When to use**: current/private facts, deterministic computation, or real-world actions are required.
**How**: expose narrow typed tools; validate and authorize calls; return structured observations; design idempotency.
**Trade-offs**: expands capability and risk; execution must remain outside model authority.

## Plan-and-Execute
**When to use**: a goal requires interdependent actions and adaptation.
**How**: define success, decompose into executable steps, act, observe, update state, and replan.
**Trade-offs**: strategic and traceable, but plans can become stale or over-detailed.

## Multi-Agent Collaboration
**When to use**: distinct expertise or parallel work yields enough benefit to offset coordination.
**How**: define roles and handoff schemas; choose topology; assign an integrator; evaluate the whole system.
**Trade-offs**: specialization and scale, but communication and ownership complexity.

## Governed Memory
**When to use**: continuity, personalization, or cross-session learning is required.
**How**: separate session, working, and durable memory; apply write/retrieval/expiry/permission policies.
**Trade-offs**: continuity improves while privacy, staleness, and retrieval noise must be controlled.

## Evaluated Adaptation
**When to use**: behavior must improve under changing tasks or environments.
**How**: generate candidate policies, score on held-out evals, enforce regression gates, promote with rollback.
**Trade-offs**: ongoing improvement, but vulnerable to reward hacking and biased feedback.

## MCP Integration
**When to use**: reusable and evolving tools/resources must work across agent hosts.
**How**: build narrow servers, discover capabilities, enforce host-side auth, and handle lifecycle/versioning.
**Trade-offs**: interoperability with additional operational and trust boundaries.

## Recovery Loop
**When to use**: tools, networks, or state transitions can fail.
**How**: classify errors; retry transient/idempotent work; checkpoint; fallback, compensate, or escalate.
**Trade-offs**: resilience adds state and branch complexity.

## Human-in-the-Loop
**When to use**: uncertainty or consequences exceed automated authority.
**How**: trigger on explicit risk/confidence rules; send a complete review packet; record decision and reason.
**Trade-offs**: stronger judgment and accountability, but review latency and fatigue.

## RAG
**When to use**: answers must rely on current, proprietary, or citable sources.
**How**: ingest with metadata, use hybrid retrieval, permission-filter, rerank, ground, cite, and abstain.
**Trade-offs**: factual grounding depends on retrieval and source quality.

## A2A Delegation
**When to use**: independent agents exchange long-running tasks and artifacts across boundaries.
**How**: discover capability, create durable task IDs, authenticate, track lifecycle, validate artifacts.
**Trade-offs**: modular interoperability with distributed-system failure modes.

## Resource-Aware Cascade
**When to use**: quality must be balanced with cost and latency.
**How**: route by complexity/risk, start with sufficient low-cost capability, verify, and escalate on failure.
**Trade-offs**: efficiency requires calibrated gates and monitoring.

## Layered Guardrails
**When to use**: agent behavior can affect users, data, systems, or reputation.
**How**: validate inputs, constrain tools, authorize actions, sandbox execution, check outputs, monitor incidents.
**Trade-offs**: lower risk at the cost of friction and false positives.

## Evaluation and Monitoring
**When to use**: always for production agents and meaningful changes.
**How**: version representative evals; score components, trajectories, and outcomes; gate releases; monitor drift.
**Trade-offs**: trustworthy iteration requires sustained dataset and operations work.
