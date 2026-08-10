# Chapter 6: Planning

## Core Idea
Translate a high-level objective into ordered, actionable subgoals with dependencies, tools, success criteria, and revision points. Planning makes an agent strategic rather than merely reactive.

## Frameworks Introduced
- **Plan-and-execute**: create a plan, execute its steps, and synthesize the result.
- **Replanning**: revise remaining steps when observations invalidate assumptions.
- **Hierarchical decomposition**: break goals into subgoals until each leaf is directly executable.

## Key Concepts
- **Goal state**: the observable condition that defines success.
- **Dependency**: an output or condition required before another step can run.
- **Executor**: component that performs a planned step using tools or specialist agents.
- **Plan state**: pending, active, completed, failed, and revised work.

## Mental Models
- A plan is a hypothesis about the path to a goal, not a promise that reality will cooperate.
- Plan only to the level needed for the next safe action; replan from evidence.

## Anti-patterns
- **Plan without execution contracts**: steps such as “research more” cannot be tested.
- **Never replan**: the agent continues after assumptions fail.
- **Overplanning**: excessive detail becomes stale before execution begins.

## Code Example
```python
while not goal.reached(state):
    step = planner.next_step(goal, state, observations)
    result = executor.run(step)
    observations.append(result)
    state = planner.update(state, result)
    if result.blocked:
        state = planner.replan(state, observations)
```
- **What it demonstrates**: planning coupled to observations and replanning.

## Reference Table
| Task | Planning approach |
|---|---|
| Stable known workflow | Static chain |
| Complex known goal | Plan-and-execute |
| Changing environment | Incremental planning + replan |
| Large multi-domain goal | Hierarchical multi-agent plan |

## Worked Example
For a competitive-analysis report, the planner defines companies and evaluation dimensions, gathers sources, verifies claims, compares evidence, drafts sections, and runs a final review. If a required source is inaccessible, it revises the evidence plan and records the limitation instead of fabricating a complete comparison.

## Key Takeaways
1. Express steps as executable actions with completion criteria.
2. Track dependencies and evidence, not only a prose checklist.
3. Replan when observations change the problem.

## Connects To
- **Ch 1**: a plan may instantiate prompt chains.
- **Ch 7**: planners delegate subgoals to specialist agents.
- **Ch 11**: goal monitoring determines whether the plan is succeeding.
