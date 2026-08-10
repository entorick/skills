# Chapter 17: Reasoning Techniques

## Core Idea
Match the reasoning strategy to the problem: decomposition for multi-step logic, sampling for ambiguity, search for branching possibilities, tools for verifiable computation, and reflection for revision. More reasoning is useful only when it improves measured outcomes.

## Frameworks Introduced
- **Chain of Thought (CoT)**: elicit intermediate decomposition for complex tasks.
- **Self-Consistency**: sample diverse solution paths and aggregate final answers.
- **Tree/Graph of Thoughts**: explore, score, prune, and combine branching partial solutions.
- **ReAct**: interleave reasoning decisions with tool actions and observations.
- **Plan-and-Solve / least-to-most**: establish subproblems before solving them.
- **Program-aided reasoning**: delegate arithmetic, code, or formal checks to deterministic tools.

## Key Concepts
- **Inference-time scaling**: spend additional compute on candidates, search, or verification.
- **Branching factor**: number of alternatives explored at a search step.
- **Verifier**: model, rule, test, or tool that scores a candidate.
- **Private reasoning vs. auditable rationale**: internal computation need not be exposed; decisions should still provide concise evidence and results.

## Mental Models
- Use the environment as part of reasoning: retrieve facts, run code, and test claims rather than thinking longer in isolation.
- Scale reasoning where uncertainty and impact justify it; stop when marginal quality no longer pays for cost.

## Anti-patterns
- **“Think harder” by default**: longer output is mistaken for better reasoning.
- **Unverified self-consistency**: majority agreement repeats a shared misconception.
- **Exposing sensitive internal traces**: raw deliberation leaks irrelevant or protected information.
- **Search without pruning**: candidate explosion consumes the budget.

## Code Example
```python
candidates = [solver.invoke(problem, temperature=0.7) for _ in range(5)]
checked = [(c, verifier.score(problem, c)) for c in candidates]
best = max(checked, key=lambda item: item[1])
if best[1] < ACCEPTANCE_SCORE:
    best = tool_assisted_solver(problem)
return concise_answer(best[0], evidence=True)
```
- **What it demonstrates**: sampled candidates, independent scoring, and tool-assisted escalation.

## Reference Table
| Problem shape | Technique |
|---|---|
| Ordered multi-step logic | CoT / least-to-most |
| Several plausible paths | Self-consistency |
| Search/optimization | Tree or graph search |
| External facts/actions | ReAct + tools |
| Exact computation | Code/formal tool |
| Draft quality | Reflection |

## Worked Example
For a scheduling optimization, the agent first extracts constraints into a schema, generates several candidate schedules, checks each with code, and asks the model to explain only the valid candidate's trade-offs. It does not rely on a verbose prose derivation to enforce hard constraints.

## Key Takeaways
1. Select a reasoning pattern from the task's structure.
2. Pair generative search with independent verification.
3. Report concise conclusions and evidence instead of raw hidden deliberation.

## Connects To
- **Ch 4**: reflection revises candidates.
- **Ch 5**: tools make reasoning verifiable.
- **Ch 16**: reasoning effort is a resource allocation decision.
