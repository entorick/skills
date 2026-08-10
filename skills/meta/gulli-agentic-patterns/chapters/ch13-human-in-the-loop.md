# Chapter 13: Human-in-the-Loop

## Core Idea
Place meaningful human judgment at decision points where automation is uncertain, high impact, ethically sensitive, or legally constrained. Human involvement is an engineered control surface, not a generic “approve?” button.

## Frameworks Introduced
- **Approval gate**: pause before a consequential action and request an informed decision.
- **Escalation on uncertainty or risk**: route ambiguous/high-impact cases to an appropriate reviewer.
- **Correction loop**: capture human edits as feedback for future evaluation or adaptation.
- **Mixed-initiative control**: let people redirect goals, constraints, or plans while the agent executes bounded work.

## Key Concepts
- **Decision boundary**: condition that requires human authority.
- **Review packet**: proposed action, evidence, alternatives, uncertainty, and consequences.
- **Reviewer routing**: selecting the human with the right domain and permission.
- **Override/audit trail**: recording the decision without silently rewriting history.

## Mental Models
- Ask humans for judgment, not clerical reconstruction of missing context.
- The review UI must make the risky difference legible in seconds.

## Anti-patterns
- **Rubber-stamp approval**: reviewers see no evidence or consequence.
- **Approval fatigue**: low-risk decisions drown out the rare important one.
- **No timeout/ownership**: paused work becomes invisible and never resolves.
- **Learning from unreviewed overrides**: corrections are generalized without evaluation.

## Code Example
```python
decision = risk_model.assess(proposed_action)
if decision.score >= HIGH_RISK or decision.confidence < 0.7:
    return review_queue.enqueue(
        proposal=proposed_action,
        evidence=evidence,
        alternatives=alternatives,
    )
return executor.run(proposed_action)
```
- **What it demonstrates**: risk- and confidence-triggered review.

## Reference Table
| Situation | Human role |
|---|---|
| Low-risk, high confidence | Monitor/audit |
| Reversible medium impact | Exception review |
| Irreversible/high impact | Pre-action approval |
| Novel or ambiguous policy | Domain decision |

## Worked Example
A loan-assistance agent may gather documents and draft an eligibility analysis, but low-confidence identity matches, adverse decisions, and policy exceptions enter a review queue. The reviewer sees source documents, model rationale summary, conflicting evidence, and available actions. The system records the final human decision and reason.

## Key Takeaways
1. Define exact triggers and the authority required.
2. Present evidence, uncertainty, alternatives, and impact.
3. Measure review latency, override rate, and approval quality.

## Connects To
- **Ch 12**: escalation is a recovery path.
- **Ch 18**: guardrails often enforce mandatory human gates.
- **Ch 19**: review outcomes become evaluation data.
