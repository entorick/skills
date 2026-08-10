# Chapter 14: Knowledge Retrieval (RAG)

## Core Idea
Retrieval-Augmented Generation grounds an agent in selected, current, or proprietary evidence. The system retrieves relevant chunks, preserves provenance, and instructs the model to answer from that context with citations or abstain when evidence is insufficient.

## Frameworks Introduced
- **RAG pipeline**: ingest → chunk → index → retrieve → rerank → construct context → generate → cite/evaluate.
- **Hybrid retrieval**: combine lexical matching with embeddings to cover exact terms and semantic similarity.
- **Query transformation**: rewrite, decompose, or expand a question to improve retrieval.
- **Grounded answering**: require claims to trace to retrieved evidence.

## Key Concepts
- **Chunking**: dividing sources while preserving semantic units and metadata.
- **Embedding**: vector representation used for similarity search.
- **Reranking**: a second-stage relevance judgment over retrieved candidates.
- **Provenance**: source, location, date, permissions, and version associated with a chunk.
- **Recall vs. precision**: finding enough useful material without flooding context with noise.

## Mental Models
- Retrieval quality sets an upper bound on grounded answer quality.
- A citation is useful only when it supports the nearby claim and points to the correct source span.

## Anti-patterns
- **Vector search only**: exact identifiers and rare terms may be missed.
- **Oversized chunks**: irrelevant text consumes context and weakens grounding.
- **No access filter**: retrieval leaks information the user cannot view.
- **Forced answer**: the model invents certainty when evidence is absent.

## Code Example
```python
candidates = hybrid_search(query, lexical_k=20, vector_k=20)
allowed = permission_filter(candidates, principal=user)
context = reranker.rank(query, allowed)[:6]
answer = llm.invoke({"question": query, "evidence": context,
                     "rule": "cite evidence or say insufficient"})
```
- **What it demonstrates**: hybrid, permission-aware retrieval followed by grounded generation.

## Reference Table
| Problem | Remedy |
|---|---|
| Missing exact names | Add lexical search |
| Too much irrelevant context | Rerank and reduce top-k |
| Multi-part question | Decompose queries |
| Stale answers | Version/date metadata + refresh |
| Unsupported claim | Citation check or abstention |

## Worked Example
An internal support bot indexes product manuals and incident runbooks with version, product, and access metadata. A query is split into product and symptom subqueries, retrieved with hybrid search, reranked, and answered only from current authorized documents. Each troubleshooting step cites its runbook section; conflicting versions are surfaced rather than blended.

## Key Takeaways
1. Preserve structure, permissions, dates, and provenance during ingestion.
2. Evaluate retrieval separately from generation.
3. Prefer abstention over an ungrounded answer.

## Connects To
- **Ch 8**: memory stores experience; RAG supplies external knowledge.
- **Ch 10**: MCP resources can expose retrievable content.
- **Ch 19**: measure recall, citation support, faithfulness, and task success.
