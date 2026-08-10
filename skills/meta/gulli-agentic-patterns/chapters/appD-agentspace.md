# Appendix D: Building an Agent with AgentSpace

## Core Idea
Enterprise agent builders connect organizational data, search, prompts, and actions behind governed user interfaces. Low-code configuration reduces implementation effort but does not remove architecture, access-control, evaluation, or lifecycle responsibilities.

## Build Checklist
1. Define a narrow business goal and measurable outcome.
2. Connect only authorized data sources and preserve document ACLs.
3. Write instructions that state scope, citation, abstention, and escalation behavior.
4. Add tools with least privilege and confirmation for side effects.
5. Test representative, adversarial, stale-data, and permission cases.
6. Pilot with trace review before broad deployment.

## Decision Rules
- Use an enterprise builder when managed identity, search, connectors, and governance outweigh low-level customization needs.
- Keep domain rules and evaluation datasets portable outside the platform.
- Treat generated/no-code configurations as versioned production assets.

## Worked Example
An HR policy assistant connects to approved documents, inherits user permissions, cites sections, refuses unsupported policy interpretation, and escalates exceptions. A release suite tests regional policy versions and ensures one employee cannot retrieve another employee's private records.

## Anti-patterns
- Assuming a connector implies correct permissions.
- Publishing before testing citation and abstention behavior.
- Encoding business policy only in an unversioned prompt field.

## Connects To
- **Ch 10**: standardized connectors and resources.
- **Ch 14**: enterprise retrieval and grounding.
- **Ch 18/19**: governance and evaluation.
