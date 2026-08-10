# Chapter 20: Prioritization

## Core Idea
When an agent has more goals or tasks than resources, rank work by value, urgency, dependency, risk, and cost; then continuously revise the ordering as the environment changes.

## Frameworks Introduced
- **Score-based prioritization**: compute a transparent score from weighted factors.
- **Deadline/urgency scheduling**: promote work as time-to-deadline shrinks.
- **Dependency-aware ordering**: unblock downstream work before isolated low-impact tasks.
- **Risk-first handling**: address safety, incident, or irreversible consequences before routine value optimization.
- **Dynamic reprioritization**: update scores after new observations or resource changes.

## Key Concepts
- **Utility**: expected contribution to the goal.
- **Urgency**: cost of delay.
- **Effort/resource cost**: time, tokens, money, or scarce tools.
- **Blocking value**: how much other work becomes possible after completion.
- **Fairness/aging**: mechanisms that prevent starvation.

## Mental Models
- Priority is a policy with explainable factors, not whatever arrived last or sounds most dramatic.
- Safety constraints and hard deadlines are gates; utility ranks the remaining feasible work.

## Anti-patterns
- **Single-factor ranking**: urgency ignores impact; value ignores deadlines and risk.
- **Priority churn**: tiny score changes constantly interrupt active work.
- **Starvation**: low-scoring tasks never receive service.
- **Ignoring switching cost**: reprioritization costs more than it saves.

## Code Example
```python
def priority(t):
    if t.safety_critical:
        return float("inf")
    return (3*t.value + 2*t.urgency + 2*t.blocking + t.age
            - 2*t.cost - 3*t.risk)

queue = sorted(feasible_tasks, key=priority, reverse=True)
```
- **What it demonstrates**: explicit factors, a safety gate, and aging.

## Reference Table
| Signal | Effect |
|---|---|
| Safety/incident risk | Immediate gate/escalation |
| Blocks many tasks | Increase priority |
| Deadline approaching | Increase urgency |
| High cost, low confidence | Decrease or seek clarification |
| Waiting too long | Age upward |

## Worked Example
An operations agent receives a security alert, a customer refund nearing SLA, routine reporting, and a large optimization job. It handles the security gate first, then the refund, then the report; the expensive optimization runs only when capacity is available. Each score and override is logged so the ordering can be audited.

## Key Takeaways
1. Encode value, urgency, dependency, risk, and cost explicitly.
2. Reprioritize on meaningful events, not continuously.
3. Add safety gates, fairness, and starvation protection.

## Connects To
- **Ch 6**: planning creates the tasks to prioritize.
- **Ch 11**: goal progress changes task value.
- **Ch 16**: resource budgets constrain feasible priorities.
