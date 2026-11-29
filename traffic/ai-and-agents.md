# AI & agent traffic

Flow already carries **LLM, MCP and agent (A2A) traffic today** — not as a special mode, but because
that traffic rides on protocols Flow already handles: HTTPS, Server-Sent Events (SSE) streaming, and
JSON-RPC over HTTP. Put Flow in front of an LLM provider, an MCP server or an agent endpoint and you
get routing, TLS, authentication, rate limiting, CORS and caching over it right now.

What is **not** here yet is the AI-aware control layer — token budgets, model routing, provider
failover, tool-level access control, iteration budgets and AI guardrails. Those belong to the gateways
on the [Roadmap](../roadmap.md#gateways). Each gateway's page below states exactly what it carries
today and what remains on the roadmap.

| Gateway | Carried today | AI-aware control (on the roadmap) |
|---|---|---|
| [LLM gateway](../llm/README.md) | HTTPS + SSE streaming | token budgets, model routing, provider failover, AI caching, guardrails |
| [MCP gateway](../mcp/README.md) | JSON-RPC over HTTP / SSE | tool-level access control, MCP-aware guardrails |
| [Agent gateway](../agents/README.md) | HTTP + JSON-RPC + SSE | iteration budgets, task correlation |

The request and response bodies (prompts, tool calls, model output) pass through unchanged — Flow
routes and secures the traffic; it does not read or rewrite the AI payload. For the streaming details,
see [Server-Sent Events](non-rest.md#server-sent-events-sse); for JSON-RPC, see [JSON-RPC](non-rest.md#json-rpc).

**Discovery and governance** — the MCP server registry, agent registry, skills registry and model
catalogue — are planned governance features, not traffic Flow carries. See [Discovery & governance](../discovery/README.md) and the [Roadmap](../roadmap.md#gateways).

## See also

- [LLM gateway](../llm/README.md) · [MCP gateway](../mcp/README.md) · [Agent gateway](../agents/README.md)
- [Non-REST APIs](non-rest.md) — SSE, JSON-RPC, gRPC and WebSocket detail
- [Discovery & governance](../discovery/README.md) — registries and the model catalogue
- [Roadmap](../roadmap.md#gateways)
