# AI gateway

Flow carries LLM, MCP and agent traffic today. You can put it in front of an LLM provider, an MCP server or an agent, and use the same routing, security and rate limits as for any other API.

> **New here?** Start with [Getting Started](../getting-started/README.md).

## Guides

| I want to put Flow in front of | Guide | What Flow carries today |
|---|---|---|
| An LLM provider | [LLM provider](put-flow-in-front-of-an-llm.md) | [LLM traffic](llm.md#carried-today) |
| An MCP server | [MCP server](put-flow-in-front-of-an-mcp-server.md) | [MCP traffic](mcp.md#carried-today) |
| An agent | [Agent](put-flow-in-front-of-an-agent.md) | [Agent traffic](agents.md#carried-today) |

This works because the traffic is HTTPS, JSON-RPC and Server-Sent Events, which Flow already carries. Prompts, tool calls and answers pass through unchanged. Every setting and policy is in the [data plane](../data-plane/README.md#reference) reference.

## Where it is going

> **Planned:** gateways that understand LLM, MCP and agent traffic, and registries for what your teams use. See [Roadmap](../roadmap.md#gateways).

| Area | Read |
|---|---|
| LLM gateway | [The LLM gateway](llm.md#the-llm-gateway) |
| MCP gateway | [The MCP gateway](mcp.md#the-mcp-gateway) |
| Agent gateway | [The agent gateway](agents.md#the-agent-gateway) |
| Registries for MCP servers, agents and skills, and the model catalogue | [Discovery & governance](discovery/README.md) |
