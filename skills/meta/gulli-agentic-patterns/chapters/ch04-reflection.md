# Chapter 4: Reflection

## Core Idea
Improve an initial result through an explicit critique-and-revision loop. Reflection spends additional inference to find omissions, contradictions, policy violations, or weak reasoning before the output is accepted.

## Frameworks Introduced
- **Self-reflection**: the producer critiques and revises its own draft using a rubric.
- **Critic–reviewer**: a separate evaluator inspects the producer's work for greater role separation and objectivity.
- **Iterative refinement**: repeat produce → evaluate → revise until a stop condition is met.

## Key Concepts
- **Rubric**: concrete criteria that turn “make it better” into a testable review.
- **Revision instruction**: prioritized feedback tied to specific defects.
- **Stop condition**: score threshold, maximum iterations, unchanged result, or exhausted budget.
- **Evaluator independence**: reducing correlated blind spots between creator and critic.

## Mental Models
- Use reflection when quality is worth extra latency and tokens.
- Critique should produce actionable deltas, not another unconstrained essay.

## Anti-patterns
- **Infinite polishing**: no iteration or budget cap.
- **Vague critique**: feedback such as “improve clarity” gives the reviser no operational target.
- **Same-context groupthink**: producer and critic share identical assumptions and evidence.

## Code Example
```python
draft = producer.invoke(task)
for _ in range(3):
    review = critic.invoke({"draft": draft, "rubric": rubric})
    if review.score >= 0.9:
        break
    draft = producer.invoke({"task": task, "draft": draft,
                             "fixes": review.required_fixes})
```
- **What it demonstrates**: bounded, rubric-driven revision.

## Reference Table
| Situation | Reviewer |
|---|---|
| Low-risk style cleanup | Self-reflection |
| Code, plans, long-form work | Dedicated critic |
| Safety or compliance | Deterministic checks + specialist + human |

## Worked Example
A coding agent writes a function and tests. A critic checks correctness, edge cases, security, style, and test adequacy. The producer receives only prioritized required fixes, revises the patch, and stops when tests pass and the critic has no high-severity findings—or after the iteration limit, at which point unresolved concerns are reported.

## Key Takeaways
1. Supply a rubric and a bounded stop rule.
2. Separate critique from revision.
3. Use independent or deterministic evaluators for high-stakes properties.

## Connects To
- **Ch 7**: critic–reviewer is a multi-agent collaboration structure.
- **Ch 17**: reflection is one reasoning technique among several.
- **Ch 19**: evaluation supplies the metrics and traces that reflection needs.
