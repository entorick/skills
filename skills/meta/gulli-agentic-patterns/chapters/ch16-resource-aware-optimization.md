# Chapter 16: Resource-Aware Optimization

## Core Idea
Allocate models, context, tools, parallelism, and reasoning effort according to task difficulty and service objectives. Resource-aware agents optimize quality subject to explicit cost, latency, energy, and capacity constraints.

## Frameworks Introduced
- **Dynamic model routing**: select a model tier from task complexity, risk, modality, and budget.
- **Cascading**: start with a cheaper method, then escalate when confidence or verification fails.
- **Context optimization**: retrieve, summarize, cache, and prune instead of sending all available text.
- **Adaptive inference**: vary reasoning effort, candidate count, or iteration depth.
- **Concurrency and batching**: improve throughput while respecting limits.

## Key Concepts
- **Service-level objective (SLO)**: target for latency, cost, reliability, or quality.
- **Quality gate**: evidence that a cheaper path is sufficient.
- **Budget envelope**: resource limit for one task or workflow.
- **Pareto frontier**: options where no objective improves without worsening another.

## Mental Models
- Do not use the most capable model everywhere; use enough capability and verify the result.
- Optimize the entire trajectory—retrieval, retries, tool calls, and aggregation—not only one model call.

## Anti-patterns
- **Static premium model**: simple tasks pay maximum latency and cost.
- **Cheap-first without escalation**: savings come from accepting low quality.
- **Context hoarding**: large prompts spend tokens on irrelevant information.
- **Ignoring tail latency**: parallel branches wait on the slowest optional worker.

## Code Example
```python
route = policy.choose(
    complexity=estimate_complexity(task),
    risk=task.risk,
    latency_budget_ms=task.slo_ms,
)
result = models[route].invoke(prune_context(task.context))
if not verifier.accept(result):
    result = models[policy.escalate(route)].invoke(task)
```
- **What it demonstrates**: policy-based model choice plus verified escalation.

## Reference Table
| Signal | Optimization |
|---|---|
| Repeated prefix/context | Cache |
| Low-complexity classification | Smaller model/rules |
| Uncertain high-impact answer | Escalate model + human/verification |
| Independent tasks | Bounded parallelism |
| Large corpus | Retrieval instead of full prompt |

## Worked Example
A support system uses rules for exact account commands, a small model for routine intent classification, and a capable model for complex troubleshooting. A verifier checks schema, citation, and policy compliance. Only failed checks escalate. Dashboards track cost and latency per resolved case, not merely per call.

## Key Takeaways
1. State the quality, cost, and latency objective explicitly.
2. Use cascades with measurable acceptance gates.
3. Optimize context and workflow shape before reducing model quality.

## Connects To
- **Ch 2**: routing is the control mechanism for model/tool selection.
- **Ch 3**: parallelism trades capacity for latency.
- **Ch 19**: evaluation calibrates policies and detects regressions.
