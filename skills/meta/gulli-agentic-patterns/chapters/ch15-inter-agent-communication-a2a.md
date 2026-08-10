# Chapter 15: Inter-Agent Communication (A2A)

## Core Idea
Agent-to-Agent (A2A) communication lets independent agents discover capabilities, delegate tasks, exchange status and artifacts, and collaborate across frameworks or organizations through standardized contracts.

## Frameworks Introduced
- **Capability discovery**: publish an agent card or equivalent description of skills, endpoints, authentication, and supported interaction modes.
- **Task lifecycle**: represent delegated work with stable identifiers and states such as submitted, working, input-required, completed, failed, or canceled.
- **Artifact exchange**: return structured results or files independently from conversational messages.
- **Asynchronous collaboration**: allow long-running work to update status without holding one synchronous call open.

## Key Concepts
- **Agent card**: machine-readable capability and connection metadata.
- **Task**: a durable unit of delegated work with ownership and lifecycle.
- **Message/part**: communication payload composed of text, data, or files.
- **Artifact**: a produced deliverable associated with a task.
- **Interoperability boundary**: contract between independently implemented agents.

## Mental Models
- A2A is for delegation between autonomous actors; MCP is for connecting an agent host to tools and resources.
- Treat remote agents as untrusted services with explicit identity, permissions, deadlines, and output validation.

## Anti-patterns
- **Protocol confusion**: using tool calls for long-running delegation or A2A for tiny deterministic functions.
- **No task identity**: retries create duplicate remote work.
- **Trust by capability description**: advertised skills replace verification and authorization.

## Code Example
```python
task = a2a.submit(
    agent="analysis-agent",
    capability="analyze_dataset",
    input={"artifact_uri": dataset_uri},
    idempotency_key=job_id,
)
result = a2a.wait(task.id, timeout=300)
ArtifactResult.model_validate(result.artifact.data)
```
- **What it demonstrates**: typed, idempotent delegation with a durable task ID.

## Reference Table
| Interaction | Protocol style |
|---|---|
| Call a deterministic operation | Function/tool call |
| Discover tools/resources | MCP |
| Delegate a task to an autonomous agent | A2A |
| Coordinate internal subagents | Framework-native orchestration or A2A boundary |

## Worked Example
A report agent discovers a remote data-analysis agent, submits a dataset artifact and success criteria, and receives progress states while other work continues. The returned analysis is schema-validated and cited in the final report. A timeout cancels the remote task or records it as incomplete; it does not silently fabricate the missing analysis.

## Key Takeaways
1. Model delegated work as durable tasks, not loose messages.
2. Separate status, messages, and artifacts.
3. Authenticate agents and validate every cross-boundary result.

## Connects To
- **Ch 7**: A2A implements collaboration across independent agents.
- **Ch 10**: MCP and A2A solve complementary interoperability problems.
- **Ch 12**: distributed tasks need timeout, retry, cancel, and deduplication semantics.
