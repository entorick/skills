# Chapter 3: Parallelization

## Core Idea
Run independent work concurrently, then join results through an explicit aggregation step. Parallelism reduces wall-clock latency and can improve coverage, but only when tasks do not depend on one another.

## Frameworks Introduced
- **Sectioning**: partition a large input or goal into independent slices, process them concurrently, and merge the outputs.
- **Voting / ensemble**: ask multiple workers to solve or judge the same problem, then combine answers to improve reliability.
- **Fan-out / fan-in**: one coordinator creates parallel tasks and one aggregator reconciles their results.

## Key Concepts
- **Independence test**: whether a worker can start without another worker's output.
- **Join barrier**: the point where all required results must be available.
- **Aggregation policy**: concatenate, rank, vote, deduplicate, or synthesize.
- **Concurrency limit**: a bound that protects rate limits, budgets, and downstream systems.

## Mental Models
- Parallelize breadth, not dependency. If B needs A, it is a chain.
- The aggregator is part of the design, not an afterthought; conflicting outputs need a resolution rule.

## Anti-patterns
- **Parallelizing dependent steps**: workers act on missing or stale context.
- **Unbounded fan-out**: rate-limit failures erase latency gains.
- **Blind concatenation**: duplicated and contradictory results reach the user unchanged.

## Code Example
```python
async def analyze(documents):
    sem = asyncio.Semaphore(8)
    async def one(doc):
        async with sem:
            return await analyst.ainvoke(doc)
    parts = await asyncio.gather(*(one(d) for d in documents))
    return await synthesizer.ainvoke({"parts": parts})
```
- **What it demonstrates**: bounded fan-out followed by synthesis.

## Reference Table
| Work shape | Pattern |
|---|---|
| Independent API fetches | Parallel fan-out |
| Multiple candidate solutions | Ensemble + judge |
| Ordered transformations | Prompt chaining |
| Shared mutable state | Serialize or isolate state |

## Worked Example
A research agent requests market, regulatory, and technical evidence at the same time. Each worker returns citations in the same schema. A synthesis agent waits for all mandatory workers, deduplicates sources, flags disagreements, and produces a report. A missing optional stream is disclosed rather than blocking forever.

## Key Takeaways
1. Prove independence before adding concurrency.
2. Bound parallelism and define timeout behavior.
3. Specify how results are reconciled, especially when they conflict.

## Connects To
- **Ch 7**: specialized agents are natural parallel workers.
- **Ch 19**: monitor per-branch latency, failure, and quality.
- **Ch 20**: prioritize mandatory branches when resources are constrained.
