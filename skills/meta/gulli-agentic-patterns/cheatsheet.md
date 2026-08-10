# Agentic Design Decision Cheatsheet

## Choose the Control Pattern
| If the task… | Start with… | Add when needed… |
|---|---|---|
| has ordered stages | Prompt chain | validation + recovery |
| branches by intent/state | Routing | confidence fallback |
| has independent work | Parallel fan-out | synthesis + timeout |
| needs a multi-step strategy | Planning | goal monitoring + replan |
| needs distinct expertise | Multi-agent | typed handoffs + owner |
| needs external action/data | Tool use | authz + idempotency |
| needs current/private evidence | RAG | hybrid retrieval + citations |
| needs reusable integrations | MCP | server lifecycle + policy |
| delegates to remote agents | A2A | durable task lifecycle |

## Escalation Tree
- Is the action outside model knowledge? → use a tool or retrieval.
- Is it irreversible, regulated, high-impact, or low-confidence? → human gate.
- Did a dependency fail?
  - transient + idempotent → bounded retry/backoff;
  - alternate source exists → disclosed fallback;
  - partial side effects → compensate/escalate;
  - policy denial → stop, do not retry.
- Is quality insufficient?
  - weak draft → reflection;
  - weak evidence → retrieve again;
  - weak capability → escalate model/agent;
  - unclear goal → ask one focused question.

## Resource Rules
| Signal | Decision |
|---|---|
| Simple, low-risk, structured | rules/small model |
| Complex but verifiable | capable model + verifier |
| Large context | retrieve/prune/cache |
| Several plausible answers | sample + independent judge |
| Optional slow branch | timeout without blocking core result |
| Repeated prefix | cache; track cache economics |

## Production Smells
- No explicit success predicate → agent decides it is “done” by fluency.
- Free-form tool arguments → execution errors and injection surface.
- Entire transcript as memory → privacy, cost, and relevance failure.
- Same model produces and approves → correlated blind spots.
- Retry without idempotency → duplicate side effects.
- Final-answer-only eval → unsafe/wasteful trajectories stay hidden.
- One premium model everywhere → cost/latency without measured benefit.
- Human approval without evidence → rubber-stamp control.

## Minimum Release Gate
1. Representative task success beats or matches baseline.
2. Tool selection, arguments, permissions, and side effects are tested.
3. Retrieval claims are supported and permission-safe.
4. High-risk actions have guardrails and human authority.
5. p95 latency, cost/task, failure, and retry rates meet targets.
6. Traces, incident response, rollback, and owners exist.
