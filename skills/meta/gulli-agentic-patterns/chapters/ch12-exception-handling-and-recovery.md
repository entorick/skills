# Chapter 12: Exception Handling and Recovery

## Core Idea
Assume tools, networks, models, data, and plans will fail. Classify failures, contain their effects, retry only when safe, and choose an explicit fallback, compensation, or escalation path.

## Frameworks Introduced
- **Retry with backoff**: repeat transient operations with bounded attempts and delay.
- **Fallback**: switch to an alternate tool, model, data source, or reduced capability.
- **Checkpoint and resume**: persist validated progress so recovery does not restart the whole workflow.
- **Compensating action**: undo or offset completed side effects when a later step fails.
- **Human escalation**: transfer context and unresolved state when automation cannot safely continue.

## Key Concepts
- **Transient vs. permanent error**: whether repetition can plausibly succeed.
- **Idempotency key**: protects side-effecting retries from duplication.
- **Circuit breaker**: temporarily stops calls to a failing dependency.
- **Dead-letter state**: durable record of work requiring inspection.

## Mental Models
- Recovery is part of the happy-path architecture in real systems.
- Retry the operation only when its semantics are safe and the cause is plausibly temporary.

## Anti-patterns
- **Retry everything**: permanent validation failures waste resources and may duplicate actions.
- **Catch and continue**: downstream steps operate on missing or corrupt results.
- **Opaque fallback**: quality degradation is hidden from the user.

## Code Example
```python
for attempt in range(3):
    try:
        return tool.call(request, idempotency_key=task_id)
    except RateLimitError:
        sleep(2 ** attempt)
    except ValidationError as exc:
        return repair_or_escalate(exc)
return fallback_or_dead_letter(request)
```
- **What it demonstrates**: error-specific, bounded recovery.

## Reference Table
| Failure | Response |
|---|---|
| Timeout/rate limit | Backoff + bounded retry |
| Invalid arguments | Repair once or fail clearly |
| Dependency outage | Circuit breaker/fallback |
| Partial side effects | Compensate or escalate |
| Policy denial | Do not retry; explain boundary |

## Worked Example
A booking agent reserves a flight and then fails while charging payment. The reservation receipt is checkpointed. The payment call uses an idempotency key; after bounded retries fail, the agent cancels the temporary reservation or hands the receipt and failure details to a human. It never creates a second booking blindly.

## Key Takeaways
1. Classify errors before deciding to retry.
2. Make side effects idempotent and checkpoint verified progress.
3. Expose fallback quality and unresolved risk.

## Connects To
- **Ch 5**: tool contracts should define stable errors.
- **Ch 11**: monitoring recognizes stalls and failure states.
- **Ch 18**: safety policy can require fail-closed behavior.
