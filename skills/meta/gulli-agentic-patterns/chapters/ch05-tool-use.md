# Chapter 5: Tool Use (Function Calling)

## Core Idea
Tools let an agent cross the boundary from language generation into verified computation, current or private data, and real-world action. The model decides what to call; application code validates, authorizes, executes, and returns the result.

## Frameworks Introduced
- **Function calling**: expose typed operations so the model can request an action with structured arguments.
- **Reason–act–observe loop**: decide on a tool, execute it, incorporate the observation, and continue until the goal or stop condition is reached.
- **Least-capability tool design**: expose narrow, composable operations instead of a universal shell or database handle.

## Key Concepts
- **Tool schema**: name, purpose, typed inputs, and expected output.
- **Tool executor**: trusted application layer that performs validation and side effects.
- **Idempotency**: making retries safe or detecting duplicate actions.
- **Permission boundary**: authorization enforced outside the model.

## Mental Models
- The LLM proposes calls; trusted code owns authority.
- Prefer returning evidence and identifiers over verbose prose so observations remain usable.

## Anti-patterns
- **Tool descriptions that overlap**: the model cannot reliably select one.
- **Model-enforced security**: prompts are not an authorization mechanism.
- **Silent side effects**: users cannot distinguish planning from execution.
- **Raw error leakage**: internal failures enter context without a stable recovery contract.

## Code Example
```python
class WeatherArgs(BaseModel):
    city: str
    units: Literal["c", "f"] = "c"

def execute(call):
    args = WeatherArgs.model_validate(call.arguments)
    authorize("weather.read")
    return get_weather(**args.model_dump())
```
- **What it demonstrates**: typed validation and external authorization before execution.

## Reference Table
| Need | Tool style |
|---|---|
| Current/private facts | Read-only query |
| Precise math or parsing | Deterministic function/code |
| Send/update/delete | Side-effecting action with confirmation/idempotency |
| Many evolving integrations | MCP (Ch 10) |

## Worked Example
A travel agent needs current weather and may send an itinerary. It can call a read-only weather tool immediately, but the email tool returns a preview first. Only after user confirmation does the executor send the message with an idempotency key and record the delivery identifier.

## Key Takeaways
1. Keep tools narrow, typed, and clearly differentiated.
2. Validate and authorize every call outside the model.
3. Design retries, confirmations, and observations before enabling side effects.

## Connects To
- **Ch 10**: MCP standardizes tool and resource integration.
- **Ch 12**: recovery handles tool and network failures.
- **Ch 18**: guardrails constrain dangerous inputs and outputs.
