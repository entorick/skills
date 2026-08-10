# Chapter 10: Model Context Protocol

## Core Idea
The Model Context Protocol (MCP) standardizes how agent hosts discover and use external tools, resources, and prompts. It separates capability providers from model-specific applications, enabling reuse and dynamic discovery.

## Frameworks Introduced
- **MCP client–server architecture**: a host connects through clients to servers that expose capabilities.
- **Dynamic capability discovery**: clients enumerate available tools/resources instead of hard-coding every integration.
- **Transport abstraction**: local stdio or network transports carry the same protocol concepts.

## Key Concepts
- **Host**: the agent application that owns the user experience and policy.
- **Client**: the connection component that speaks MCP to one server.
- **Server**: a provider of tools, resources, or prompt templates.
- **Tool**: an executable operation; **resource**: retrievable context; **prompt**: reusable interaction template.
- **Capability negotiation**: determining what both sides support.

## Mental Models
- Function calling describes a model's requested operation; MCP describes how a host finds and communicates with capability providers.
- Standardization reduces integration coupling, not the need for authentication, authorization, and sandboxing.

## Anti-patterns
- **Treat MCP as a trust boundary**: protocol compatibility does not make a server safe.
- **Expose broad primitives**: universal filesystem or shell access defeats least privilege.
- **Ignore lifecycle**: server startup, reconnect, timeout, and version behavior remain undefined.

## Code Example
```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("weather")

@mcp.tool()
def forecast(city: str) -> dict:
    """Return the current forecast for a city."""
    return weather_backend.lookup(city)

mcp.run()
```
- **What it demonstrates**: a narrowly scoped capability exposed through an MCP server.

## Reference Table
| Need | Prefer |
|---|---|
| Few fixed functions in one app | Direct function calling |
| Reusable/evolving integrations | MCP |
| Agent-to-agent delegation | A2A (Ch 15) |
| Internal document answers | RAG/resource retrieval |

## Worked Example
An enterprise assistant connects to separate calendar, CRM, and document MCP servers. At startup it discovers each server's schemas. Workspace policy hides write tools from read-only users; every call still passes through host authorization and audit logging. A new CRM search capability becomes available without changing the model prompt or redeploying the other servers.

## Key Takeaways
1. Use MCP for interoperable, discoverable capability ecosystems.
2. Keep authority and policy in the host/executor layer.
3. Design server schemas, errors, timeouts, and versions as production APIs.

## Connects To
- **Ch 5**: tools are the executable capabilities MCP can expose.
- **Ch 14**: resources can supply retrieval context.
- **Ch 15**: A2A coordinates agents; MCP connects agents to capabilities.
