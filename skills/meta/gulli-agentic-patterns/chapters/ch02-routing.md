# Chapter 2: Routing

## Core Idea
Routing gives an agent conditional control flow: inspect the current input or state, select the best specialist, tool, model, or recovery path, and make the choice observable.

## Frameworks Introduced
- **Rule-based routing**: choose with deterministic predicates when categories are stable and auditability matters.
- **Embedding-based routing**: compare semantic similarity when intent is fuzzy but route descriptions are well separated.
- **Classifier routing**: train a discriminative model when labeled traffic exists and high-volume decisions justify specialization.
- **LLM-based routing**: use constrained generation for nuanced, evolving categories; validate the returned route against an allowlist.

## Key Concepts
- **Route**: a named destination with a declared capability and input contract.
- **Fallback route**: clarification, safe default, or human escalation for low-confidence cases.
- **Confidence threshold**: the boundary below which the router should not guess.
- **Control plane**: logic that decides where work goes, separate from the workers that perform it.

## Mental Models
- Choose the cheapest mechanism that can reliably separate the routes.
- A router is a policy decision point, so log its inputs, selected route, confidence, and fallback reason.

## Anti-patterns
- **Free-form route names**: small wording changes break dispatch.
- **No unknown path**: ambiguous requests are forced into an unsafe specialist.
- **Router does the work**: classification and execution become entangled and difficult to test.

## Code Example
```python
Route = Literal["orders", "product", "support", "clarify"]

def dispatch(query: str) -> Route:
    result = router.with_structured_output(RouteDecision).invoke(query)
    return result.route if result.confidence >= 0.75 else "clarify"
```
- **What it demonstrates**: schema-constrained routing with an explicit confidence fallback.

## Reference Table
| Router | Strength | Cost/Risk |
|---|---|---|
| Rules | deterministic, auditable | brittle at category edges |
| Embeddings | fast semantic matching | threshold calibration |
| Classifier | efficient at scale | labeled data and drift |
| LLM | nuanced and adaptable | latency, cost, nondeterminism |

## Worked Example
A support agent classifies a message as order status, product information, technical support, or unclear. Order requests call the order API, product questions search the catalog, technical issues enter a troubleshooting chain, and uncertain messages ask one focused clarifying question.

## Key Takeaways
1. Separate selection from execution.
2. Constrain route labels and measure confidence.
3. Design the fallback before adding more destinations.

## Connects To
- **Ch 5**: routing often selects among tools.
- **Ch 7**: it can dispatch to specialist agents.
- **Ch 16**: routers can choose models based on cost, latency, and quality.
