# Appendix C: Quick Overview of Agentic Frameworks

## Core Idea
Choose an agent framework from required orchestration, state, interoperability, deployment, observability, and governance—not from demo popularity. The patterns in this skill are portable across frameworks.

## Comparison Questions
| Dimension | Ask |
|---|---|
| Control flow | Graph, sequential, event-driven, or free-form loop? |
| State | Where are checkpoints, sessions, and long-term memory stored? |
| Tools | How are schemas, auth, MCP, and side effects handled? |
| Multi-agent | What handoff, parallel, hierarchy, and A2A primitives exist? |
| Reliability | Are retries, timeouts, cancellation, and replay first-class? |
| Evaluation | Can traces and component metrics be exported? |
| Deployment | What runtime, scaling, and security boundaries are required? |

## Selection Method
1. Write the workflow and safety constraints without framework terminology.
2. Implement one representative vertical slice.
3. Measure trace clarity, failure recovery, latency, and customization cost.
4. Prefer the smallest framework that preserves explicit control.

## Anti-patterns
- Letting a framework's abstractions define the product's behavior.
- Hiding critical state or policy inside opaque agent loops.
- Migrating before measuring a concrete limitation.

## Connects To
- **Ch 7**: collaboration topology should precede framework choice.
- **Ch 10/15**: MCP and A2A reduce vendor coupling.
- **Ch 19**: observability is a selection criterion.
