# Chapter 11: Goal Setting and Monitoring

## Core Idea
Convert intent into explicit goals, measurable success criteria, and continuous progress checks. Monitoring lets an agent detect stalls, divergence, or completion rather than merely executing steps until a token or iteration limit ends.

## Frameworks Introduced
- **Goal decomposition**: translate an objective into subgoals with dependencies.
- **Progress monitoring**: compare current state with target conditions after meaningful actions.
- **Feedback control**: adjust actions when observed progress differs from the desired trajectory.

## Key Concepts
- **Goal predicate**: a testable condition that represents success.
- **Milestone**: an intermediate state proving material progress.
- **Progress signal**: completed artifacts, metric change, tool evidence, or validated state.
- **Stall detector**: identifies repeated actions or lack of measurable improvement.

## Mental Models
- A goal is an observable target state, not a topic such as “improve quality.”
- Monitor outcomes, not activity; ten tool calls are not evidence of progress.

## Anti-patterns
- **Unmeasurable objectives**: completion depends on the agent declaring itself done.
- **Metric tunnel vision**: one proxy replaces the real goal.
- **No stall policy**: the agent loops without escalating or replanning.

## Code Example
```python
goal = Goal(
    success=lambda s: s.tests_pass and s.coverage >= 0.85,
    max_steps=12,
)
while not goal.success(state) and state.steps < goal.max_steps:
    state = execute_next(plan, state)
    if monitor.is_stalled(state.history):
        plan = replan_or_escalate(state)
```
- **What it demonstrates**: measurable completion and a stall-triggered control action.

## Reference Table
| Signal | Response |
|---|---|
| On trajectory | Continue |
| New evidence invalidates plan | Replan |
| Repeated no-progress state | Change strategy/escalate |
| Success predicate satisfied | Stop and report evidence |

## Worked Example
An onboarding agent's goal is not “onboard the employee” but verified account creation, mandatory training assignment, manager introduction sent, and equipment order recorded. It checks each milestone from system receipts. A blocked account request triggers escalation; it does not mark the overall goal complete.

## Key Takeaways
1. Define success and failure before execution.
2. Track evidence-bearing milestones.
3. Detect stalls and connect them to replanning or escalation.

## Connects To
- **Ch 6**: plans are judged against goals.
- **Ch 12**: monitoring detects recoverable and terminal failures.
- **Ch 19**: production evaluation supplies long-horizon monitoring.
