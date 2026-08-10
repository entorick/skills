# Appendix A: Advanced Prompting Techniques

## Core Idea
Prompting is the design of instructions and examples; context engineering is the broader discipline of assembling the system rules, history, retrieved evidence, tool results, and runtime state that make an agent effective.

## Techniques
- **Zero-/few-shot prompting**: add examples when task format or decision boundaries are difficult to infer.
- **Role and instruction separation**: state authority, objective, constraints, input, and expected output distinctly.
- **Delimiters and schemas**: isolate untrusted content and request machine-checkable output.
- **Chain of Thought / least-to-most**: decompose complex reasoning, while returning concise conclusions rather than raw private deliberation.
- **Self-consistency**: sample several paths and verify/aggregate answers.
- **Prompt optimization**: evaluate prompt variants on a representative dataset instead of editing by intuition.

## Decision Rules
| Need | Technique |
|---|---|
| Stable output contract | JSON/schema + validation |
| Novel task format | Few-shot examples |
| Multi-step logic | Decomposition/tool-assisted reasoning |
| Current/private evidence | Retrieval/tool context |
| Repeated production task | Versioned prompts + evals |

## Worked Example
For entity extraction, define a Pydantic model, provide one positive and one edge-case example, delimit the source text, request JSON, validate it, and repair only validation failures. This is more reliable than asking for a “well-formatted answer.”

## Anti-patterns
- Treating prompt wording as a substitute for missing data or permissions.
- Including contradictory instructions at the same priority.
- Optimizing on one hand-picked example.

## Connects To
- **Ch 1**: chains compose focused prompts.
- **Ch 17**: reasoning techniques scale inference.
- **Ch 19**: evaluations turn prompting into engineering.
