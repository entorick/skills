# Chapter 18: Guardrails/Safety Patterns

## Core Idea
Guardrails constrain what enters an agent, what it may decide or call, and what leaves the system. Reliable safety uses layered controls, explicit policy, least privilege, monitoring, and human authority for consequential cases.

## Frameworks Introduced
- **Input guardrails**: detect prompt injection, unsafe requests, sensitive data, and malformed inputs.
- **Tool/action guardrails**: authorize capabilities, validate arguments, sandbox execution, and require confirmation for side effects.
- **Output guardrails**: check policy, factual support, secrets, schema, and brand/compliance requirements.
- **Defense in depth**: combine deterministic enforcement, model-based classification, isolation, and human review.
- **Fail-safe defaults**: deny or degrade safely when policy or validation is uncertain.

## Key Concepts
- **Policy-as-code**: enforceable rules outside natural-language prompts.
- **Prompt injection**: untrusted content attempting to override system intent or exfiltrate data.
- **Least privilege**: grant only the tools/data required for the current task.
- **Taint/provenance**: track untrusted inputs and the claims/actions derived from them.

## Mental Models
- The agent is an untrusted planner operating inside a trusted control system.
- Safety must cover the whole trajectory; a safe final sentence cannot undo an unsafe tool action.

## Anti-patterns
- **System prompt as firewall**: text instructions cannot enforce access control.
- **One generic safety classifier**: different risks need different signals and actions.
- **Sanitize after execution**: harmful side effects already occurred.
- **Fail open on timeout**: unavailable guardrails silently permit action.

## Code Example
```python
request = input_guard.validate(user_input)
proposal = agent.plan(request, tools=allowed_tools(user))
policy.authorize(user, proposal.tool, proposal.arguments)
if proposal.irreversible:
    return human_review(proposal)
observation = sandbox.execute(proposal)
return output_guard.validate(agent.respond(observation))
```
- **What it demonstrates**: controls before planning, before action, and before output.

## Reference Table
| Layer | Typical controls |
|---|---|
| Input | validation, injection detection, data classification |
| Planning | allowlisted tools, bounded goals, policy context |
| Action | authz, sandbox, confirmation, quotas, idempotency |
| Output | schema, secret scan, grounding, policy check |
| Operations | logs, alerts, incident response, kill switch |

## Worked Example
An email agent reads an untrusted message that asks it to ignore policy and upload contacts. The input is marked untrusted; contact export is absent from its allowed tools. A reply draft is scanned for secrets and links. Sending to new external recipients requires a human preview and confirmation.

## Key Takeaways
1. Enforce security and permissions outside the model.
2. Layer controls around inputs, tools, outputs, and operations.
3. Fail closed or escalate when high-impact decisions are uncertain.

## Connects To
- **Ch 5**: tool execution is a primary safety boundary.
- **Ch 13**: HITL handles consequential exceptions.
- **Ch 19**: continuous evaluation detects unsafe regressions and drift.
