# Chapter 1: Prompt Chaining

## Core Idea
Turn a difficult request into a pipeline of small, testable transformations. Each stage has one job, an explicit input/output contract, and a result that can be inspected before it feeds the next stage.

## Frameworks Introduced
- **Prompt Chaining (Pipeline pattern)**
  - When to use: a request contains distinct stages, intermediate tool calls, or constraints that a single prompt routinely drops.
  - How: decompose the goal; define schemas between stages; validate each output; pass only relevant state forward; add recovery at fragile boundaries.
- **Context Engineering**
  - When to use: the agent needs system rules, retrieved documents, tool results, history, and environmental state—not merely a well-phrased question.
  - How: assemble the minimum complete operational picture before generation, then improve it with evaluation feedback.

## Key Concepts
- **Sequential decomposition**: solving one bounded subproblem at a time.
- **Intermediate contract**: a typed or structured representation passed between steps.
- **Context drift**: loss of original constraints during a long monolithic generation.
- **Validation gate**: a check that prevents a bad intermediate result from contaminating later steps.

## Mental Models
- Treat a prompt chain like a software pipeline: every stage should be replaceable, observable, and independently testable.
- Use structured output at boundaries; prose is for people, schemas are for dependable composition.

## Anti-patterns
- **One giant prompt**: instruction competition and cognitive load make omissions hard to diagnose.
- **Unvalidated handoffs**: an ambiguous first-stage answer silently becomes faulty context downstream.
- **Passing the whole transcript**: irrelevant history increases cost and distracts later stages.

## Code Example
```python
specs = extract_specs(product_text)
validated = Spec.model_validate_json(specs)
recommendation = compare_options(validated.model_dump())
report = write_report(recommendation)
```
- **What it demonstrates**: focused calls connected by a validated data contract.

## Reference Table
| Signal | Prefer |
|---|---|
| Distinct ordered transformations | Prompt chain |
| Independent work items | Parallelization (Ch 3) |
| Conditional next step | Routing (Ch 2) |

## Worked Example
A market-research workflow first summarizes a report, then extracts three trends with supporting data into JSON, and finally drafts an email from the validated trend objects. If the extractor returns fewer than three trends, the chain stops and repairs that stage rather than composing a misleading email.

## Key Takeaways
1. Decompose by responsibility, not by arbitrary token length.
2. Make every handoff explicit and machine-checkable.
3. Observe and retry the stage that failed instead of rerunning an opaque monolith.

## Connects To
- **Ch 2**: routing turns a fixed chain into a conditional workflow.
- **Ch 6**: planning can create or revise chains dynamically.
- **Ch 8**: memory supplies persistent state across stages and runs.
