# Chapter 8: Memory Management

## Core Idea
Memory lets an agent preserve useful state beyond one model call. Reliable designs distinguish transient conversation state from durable knowledge, retrieve only what is relevant, and give users control over retention.

## Frameworks Introduced
- **Session memory**: track messages and identifiers for one conversation or task.
- **Working state / scratchpad**: store intermediate plans, tool observations, and progress.
- **Long-term memory**: retain reusable preferences, facts, and successful experiences across sessions.
- **Summarizing memory**: compact old context while preserving decisions and unresolved obligations.

## Key Concepts
- **Memory write policy**: rules for what deserves persistence.
- **Retrieval policy**: relevance, recency, importance, and permission filters applied before recall.
- **Episodic memory**: records of past interactions or outcomes.
- **Semantic memory**: generalized facts or preferences derived from experience.
- **Forgetting**: expiry, deletion, supersession, or compaction of stale information.

## Mental Models
- Memory is a database with governance, not an ever-growing transcript.
- Separate current task state, user profile, and general knowledge because they have different lifetimes and permissions.

## Anti-patterns
- **Store everything**: cost, privacy risk, and retrieval noise grow without bound.
- **Recall without provenance**: stale memories are treated as current truth.
- **Implicit profile changes**: guesses become durable facts without user confirmation.

## Code Example
```python
session.state["plan"] = current_plan
if candidate.kind == "preference" and candidate.confirmed:
    memory.upsert(user_id, candidate, ttl_days=180)

recalled = memory.search(query, user_id=user_id, top_k=5)
context = [m for m in recalled if m.permission == "usable"]
```
- **What it demonstrates**: distinct working state and governed long-term memory.

## Reference Table
| Need | Store |
|---|---|
| Current multi-step progress | Session state |
| Recent conversational continuity | Bounded message buffer/summary |
| Confirmed durable preference | Long-term memory |
| Source facts | Knowledge store with provenance |

## Worked Example
A travel agent keeps dates and candidate flights in session state. It asks before saving a seat preference to long-term memory. On a later trip it retrieves that preference with its timestamp, but verifies it if the request conflicts. Payment details are never written to conversational memory.

## Key Takeaways
1. Define write, retrieval, expiry, and deletion policies together.
2. Retrieve a small relevant set rather than replaying all history.
3. Preserve provenance and let users correct or remove memories.

## Connects To
- **Ch 9**: adaptation learns from accumulated outcomes.
- **Ch 14**: RAG retrieves external knowledge; memory retrieves agent/user history.
- **Ch 18**: privacy guardrails constrain retention and recall.
