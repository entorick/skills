# Chapter 7: Multi-Agent Collaboration

## Core Idea
Decompose a complex objective across specialized agents with explicit roles, communication contracts, coordination topology, and a final integration policy. Specialization helps only when orchestration prevents duplicated, conflicting, or orphaned work.

## Frameworks Introduced
- **Sequential handoff**: one specialist completes work and transfers a typed result to the next.
- **Parallel specialists**: independent agents work concurrently, followed by synthesis.
- **Debate and consensus**: agents with different evidence or perspectives challenge candidates before selection.
- **Manager–worker hierarchy**: a coordinator decomposes, delegates, monitors, and integrates.
- **Critic–reviewer**: producers create; reviewers test correctness, policy, security, or quality.
- **Agent as a Tool**: a parent invokes a specialist through a bounded interface.

## Key Concepts
- **Role contract**: responsibility, inputs, tools, outputs, and stop conditions.
- **Shared ontology**: common vocabulary and schemas for inter-agent exchange.
- **Topology**: sequential, parallel, hierarchical, peer-to-peer, or hybrid interaction.
- **Coordinator**: owner of task decomposition and final coherence.

## Mental Models
- Add an agent only when specialization or independence outweighs coordination cost.
- Treat every handoff as an API boundary, not an informal conversation.

## Anti-patterns
- **Role overlap**: several agents do the same work with no reconciliation policy.
- **Chatty swarm**: communication cost exceeds useful computation.
- **No final owner**: partial results never become one accountable answer.
- **Shared unbounded memory**: irrelevant or sensitive state leaks across roles.

## Code Example
```python
tasks = manager.decompose(goal)
results = parallel_run({
    "research": researcher.run(tasks["research"]),
    "analysis": analyst.run(tasks["analysis"]),
})
review = critic.check(results, rubric)
return manager.synthesize(results, review)
```
- **What it demonstrates**: explicit decomposition, parallel specialists, critique, and synthesis.

## Reference Table
| Need | Topology |
|---|---|
| Ordered expertise | Sequential handoff |
| Independent evidence | Parallel + synthesis |
| Quality challenge | Producer–critic |
| Dynamic subgoals | Manager–worker |
| Reusable capability | Agent as a Tool |

## Worked Example
A software feature is split among a scaffolder, test engineer, documenter, and reviewer. Each receives a bounded briefing and returns a patch or report in a declared format. The orchestrator checks dependencies, merges compatible work, and resolves review findings; no worker can publish or approve its own output.

## Key Takeaways
1. Define roles and interfaces before choosing an orchestration framework.
2. Make coordination and synthesis explicit.
3. Measure whether extra agents improve quality or latency enough to justify cost.

## Connects To
- **Ch 3**: parallelization accelerates independent agents.
- **Ch 15**: A2A enables interoperable agent communication.
- **Ch 19**: evaluate both individual agents and the end-to-end trajectory.
