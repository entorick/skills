# Chapter 9: Learning and Adaptation

## Core Idea
An adaptive agent improves its strategy, prompts, tools, or policies from feedback and outcomes. Learning must be evaluated and gated; otherwise the system merely reinforces noise or its own mistakes.

## Frameworks Introduced
- **Feedback loop**: observe performance, derive a change, test it, and retain only improvements.
- **Self-improving agent**: generate candidate modifications to code or policy and evaluate them against a benchmark.
- **Evolutionary search**: mutate and combine candidate solutions, then select by measured fitness (as illustrated by systems such as AlphaEvolve/OpenEvolve).
- **Online adaptation**: adjust behavior as the environment or user needs change.

## Key Concepts
- **Feedback signal**: explicit ratings, task success, test outcomes, or operational metrics.
- **Candidate policy**: proposed prompt, plan, model, tool sequence, or code change.
- **Fitness function**: the measurable criterion used to compare candidates.
- **Regression guard**: checks that protect previously successful capabilities.

## Mental Models
- Treat every self-change as an experiment with a control and rollback path.
- Optimize against representative outcomes, not a single memorable success.

## Anti-patterns
- **Learning from self-approval**: the same agent invents and accepts its change without independent evidence.
- **Production mutation without gates**: a candidate becomes live before tests and review.
- **Reward hacking**: the agent improves the metric while harming the real objective.

## Code Example
```python
baseline = evaluate(current_policy, eval_set)
candidates = propose_variants(current_policy, failures)
scored = [(c, evaluate(c, eval_set)) for c in candidates]
winner, score = max(scored, key=lambda item: item[1].primary)
if score.passes_regressions and score.primary > baseline.primary:
    registry.promote(winner)
```
- **What it demonstrates**: evaluated, gated adaptation rather than uncontrolled self-modification.

## Reference Table
| Feedback | Use |
|---|---|
| Unit tests / exact answers | Automated selection |
| Human preference | Ranking with bias checks |
| Production telemetry | Drift detection and candidate generation |
| Safety incidents | Guardrail update + mandatory review |

## Worked Example
A coding agent records tasks where its first patch fails tests. It groups failures, proposes prompt/tool-policy variants, runs them on a held-out task suite, and promotes a candidate only if it improves solve rate without worsening security or latency thresholds. The old policy remains available for rollback.

## Key Takeaways
1. Couple adaptation to independent evaluation.
2. Preserve baselines, held-out tests, and rollback.
3. Watch for drift, bias, and metric gaming.

## Connects To
- **Ch 4**: reflection produces candidate improvements inside a task.
- **Ch 19**: evaluation provides fitness and regression signals.
- **Ch 21**: exploration searches for novel candidate strategies.
