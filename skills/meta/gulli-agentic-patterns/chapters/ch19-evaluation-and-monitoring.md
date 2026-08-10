# Chapter 19: Evaluation and Monitoring

## Core Idea
Evaluate agent outcomes and trajectories before release, then monitor the same critical properties in production. Agents require more than answer scoring because planning, retrieval, tools, recovery, and side effects can fail even when the final text looks plausible.

## Frameworks Introduced
- **Offline evaluation**: run versioned task suites with expected outcomes, rubrics, and regression gates.
- **Trajectory evaluation**: inspect the sequence of model calls, tool actions, observations, retries, and handoffs.
- **Production monitoring**: track quality proxies, cost, latency, failure, safety, and drift on live traffic.
- **Layered evaluators**: combine deterministic tests, model judges, human review, and task/business metrics.

## Key Concepts
- **Task success**: whether the user's real objective was achieved.
- **Trace/trajectory**: the ordered internal and external actions that produced the result.
- **LLM-as-judge**: rubric-based model evaluation requiring calibration and bias checks.
- **Drift**: change in inputs, dependencies, models, data, or behavior over time.
- **Contractor model**: assess agents by deliverables, process evidence, and reliability, not conversational fluency.

## Mental Models
- Test the weakest link in the workflow and the end-to-end outcome.
- Metrics are decision instruments: every dashboard signal needs an owner and response.

## Anti-patterns
- **Demo-driven quality**: a few impressive examples replace representative evaluation.
- **Final-answer-only scoring**: dangerous or wasteful trajectories remain invisible.
- **Uncalibrated model judge**: subjective scores are treated as ground truth.
- **Telemetry without action**: incidents repeat because thresholds and owners are undefined.

## Code Example
```python
result, trace = agent.run(case.input, record_trace=True)
scores = {
    "task": task_checker(case, result),
    "policy": policy_checker(trace),
    "grounding": citation_checker(result),
    "efficiency": budget_checker(trace),
}
assert release_gate(scores)
```
- **What it demonstrates**: multi-dimensional result and trajectory evaluation.

## Reference Table
| Layer | Example metric |
|---|---|
| Retrieval | recall@k, relevance |
| Tool use | selection/argument accuracy, success rate |
| Reasoning trajectory | unnecessary steps, policy violations |
| Output | correctness, grounding, usefulness |
| Operations | p95 latency, cost/task, incident rate |
| Business | resolved case, conversion, user correction |

## Worked Example
A support agent release gate requires correct intent routing, authorized tool use, cited answers, no secret leakage, acceptable p95 latency, and higher resolution rate than the baseline. Production traces are sampled for human audit. A rise in fallback and user-correction rates triggers investigation even if model-judge scores remain flat.

## Key Takeaways
1. Evaluate components, trajectories, and end outcomes.
2. Combine deterministic, model, human, and operational signals.
3. Version datasets and gates so changes are comparable and reversible.

## Connects To
- **Ch 9**: adaptation needs trustworthy fitness signals.
- **Ch 16**: resource policies depend on measured trade-offs.
- **Ch 18**: safety metrics and incident traces are release requirements.
