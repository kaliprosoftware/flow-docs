# MCP gateway

Flow **carries MCP traffic today**. The Model Context Protocol uses JSON-RPC over HTTP (Streamable
HTTP, with Server-Sent Events for streaming) — protocols Flow already handles — so you can put Flow in
front of an MCP server now and get routing, TLS, authentication, rate limiting and CORS over that
traffic.

The **MCP-aware control layer** on top (tool-level access control, MCP-aware guardrails) is the MCP
gateway on the roadmap; see the callout below.

> **New here?** Start with [What Flow carries](../data-plane/what-flow-carries.md). For the transport, see [JSON-RPC](../data-plane/what-flow-carries.md#json-rpc) and [Server-Sent Events](../data-plane/streaming-and-websocket.md#server-sent-events-sse).

## Carried today

| What | How |
|---|---|
| Routing to one or more MCP servers | by path or header — see [Routing](../configuration/routing.md) |
| JSON-RPC over HTTP | proxied transparently — see [JSON-RPC](../data-plane/what-flow-carries.md#json-rpc) |
| Streaming (Streamable HTTP / SSE) | streamed through without a downstream timeout — see [SSE](../data-plane/streaming-and-websocket.md#server-sent-events-sse) |

```kdl
route {
    name "mcp-server"
    match {
        path-prefix "/mcp"
    }
    allowed-methods "GET" "POST" "DELETE"
    allowed-protocols "https" "h1" "h2"
    connectors {
        "mcp-server.internal:8080"
    }
}
```

For a complete configuration, see [Put Flow in front of an MCP server](put-flow-in-front-of-an-mcp-server.md).

The JSON-RPC calls and their results pass through unchanged — Flow routes and secures the traffic; it
does not read the tool calls.

## Policies that already apply

- [Token authentication](../policies/token-auth.md) and [IP restriction](../policies/ip-restriction.md) — control who may reach the server.
- [Rate limiting](../policies/rate-limiting.md) — cap request volume, for all calls or [for one tool](put-flow-in-front-of-an-mcp-server.md).
- [CORS](../policies/cors.md), [header](../policies/header-transform.md) and [URI](../policies/uri-transform.md) rewriting.

## The MCP gateway

The MCP-aware control is on the roadmap:

> **Planned:** tool-level access control, and MCP-aware guardrails. See [Roadmap](../roadmap.md#gateways).

Where teams register MCP servers for discovery and governance is the planned [MCP registry](discovery/mcp-registry.md). See [Roadmap](../roadmap.md#gateways).

## See also

- [AI gateway](README.md) — the overview across LLM, MCP and A2A
- [LLM gateway](llm.md) · [Agent gateway](agents.md)
- [Roadmap](../roadmap.md#gateways) — statuses for everything above
