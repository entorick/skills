# Chapter 21: Exploration and Discovery

## Core Idea
Explore when the solution space is open-ended or poorly understood. Generate diverse hypotheses, seek information that reduces uncertainty, test candidates, and convert discoveries into validated knowledge rather than prematurely optimizing the first plausible answer.

## Frameworks Introduced
- **Hypothesis generation and testing**: propose explanations or strategies, design tests, and update from results.
- **Explore–exploit balance**: allocate effort between discovering alternatives and using the current best option.
- **Novelty search**: reward meaningfully different candidates when local optimization would converge too early.
- **Scientific agent loop**: literature/evidence review → hypothesis → experiment → analysis → replication.

## Key Concepts
- **Unknown unknown**: relevant possibility not represented in the current plan.
- **Information gain**: expected reduction in uncertainty from an observation or experiment.
- **Diversity**: nonredundant hypotheses, data sources, or solution families.
- **Validation**: independent evidence that a discovery is real and useful.

## Mental Models
- Exploration maximizes learning; exploitation maximizes immediate reward.
- Novel output is a candidate, not a discovery, until evidence survives validation and replication.

## Anti-patterns
- **Premature convergence**: first plausible hypothesis becomes the plan.
- **Novelty without evaluation**: unusual ideas are rewarded regardless of usefulness.
- **Unbounded search**: no budget, stopping rule, or decision deadline.
- **Confirmation-only experiments**: tests are designed to support rather than challenge a hypothesis.

## Code Example
```python
hypotheses = generator.diverse_candidates(problem, n=12)
tests = [designer.discriminating_test(h, hypotheses) for h in hypotheses]
results = experiment_runner.run(prioritize_information_gain(tests))
posterior = evaluator.update(hypotheses, results)
return select_or_explore_more(posterior, budget_remaining)
```
- **What it demonstrates**: diverse candidates, discriminating tests, and evidence-based selection.

## Reference Table
| Situation | Bias |
|---|---|
| Stable known solution | Exploit |
| High uncertainty/high upside | Explore |
| Cheap reversible test | Explore more |
| Expensive/irreversible action | Validate deeply, then exploit |
| Homogeneous candidates | Increase diversity |

## Worked Example
A scientific agent searching for a new material collects prior evidence, generates mechanistically distinct hypotheses, ranks experiments by information gain and cost, runs simulations, and sends only promising candidates to physical validation. Negative results update the search instead of being discarded.

## Key Takeaways
1. Generate diverse, falsifiable hypotheses.
2. Choose experiments for information gain, not confirmation.
3. Bound exploration and require independent validation.

## Connects To
- **Ch 9**: adaptation retains validated improvements.
- **Ch 17**: search-based reasoning explores candidate paths.
- **Ch 19**: evaluation distinguishes novelty from progress.
