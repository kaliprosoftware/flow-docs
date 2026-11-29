# MCP gateway

Flow **carries MCP traffic today**. The Model Context Protocol uses JSON-RPC over HTTP (Streamable
HTTP, with Server-Sent Events for streaming) — protocols Flow already handles — so you can put Flow in
front of an MCP server now and get routing, TLS, authentication, rate limiting and CORS over that
traffic.

The **MCP-aware control layer** on top (tool-level access control, MCP-aware guardrails) is the MCP
gateway on the roadmap; see the callout below.

> **New here?** Start with [Traffic & APIs](../traffic/README.md). For the transport, see [JSON-RPC](../traffic/non-rest.md#json-rpc) and [Server-Sent Events](../traffic/non-rest.md#server-sent-events-sse).

## Carried today

| What | How |
|---|---|
| Routing to one or more MCP servers | by path or header — see [Routing](../configuration/routing.md) |
| JSON-RPC over HTTP | proxied transparently — see [JSON-RPC](../traffic/non-rest.md#json-rpc) |
| Streaming (Streamable HTTP / SSE) | streamed through without a downstream timeout — see [SSE](../traffic/non-rest.md#server-sent-events-sse) |

```kdl
route {
    name "mcp-server"
    match {
        path-prefix "/mcp"
    }
    connectors {
        "mcp-server.internal:8080"
    }
}
```

The JSON-RPC calls and their results pass through unchanged — Flow routes and secures the traffic; it
does not read the tool calls.

## Policies that already apply

- [Token authentication](../policies/token-auth.md) and [IP restriction](../policies/ip-restriction.md) — control who may reach the server.
- [Rate limiting](../policies/rate-limiting.md) — cap request volume (per request, not per tool call).
- [CORS](../policies/cors.md), [response caching](../policies/cache-response.md), [header](../policies/header-transform.md) and [URI](../policies/uri-transform.md) rewriting.

## The MCP gateway

The MCP-aware control is on the roadmap:

> **Planned:** tool-level access control and rate limits, and MCP-aware guardrails. See [Roadmap](../roadmap.md#gateways).

Where teams register MCP servers for discovery and governance is the planned [MCP registry](../discovery/mcp-registry.md). See [Roadmap](../roadmap.md#gateways).

## See also

- [AI & agent traffic](../traffic/ai-and-agents.md) — the overview across LLM, MCP and A2A
- [LLM gateway](../llm/README.md) · [Agent gateway](../agents/README.md)
- [Roadmap](../roadmap.md#gateways) — statuses for everything above
