# Agent gateway

Flow **carries agent (A2A) traffic today**. Agent-to-agent traffic is HTTP with JSON-RPC, and
Server-Sent Events for streaming — protocols Flow already handles — so you can put Flow in front of an
agent endpoint now and get routing, TLS, authentication, rate limiting and CORS over that traffic.

The **agent-aware control layer** on top (iteration budgets, task correlation across delegations) is
the agent gateway on the roadmap; see the callout below.

> **New here?** Start with [What Flow carries](../data-plane/what-flow-carries.md). For the transport, see [JSON-RPC](../data-plane/what-flow-carries.md#json-rpc) and [Server-Sent Events](../data-plane/streaming-and-websocket.md#server-sent-events-sse).

## Carried today

| What | How |
|---|---|
| Routing to one or more agent endpoints | by path or header — see [Routing](../configuration/routing.md) |
| HTTP + JSON-RPC | proxied transparently — see [JSON-RPC](../data-plane/what-flow-carries.md#json-rpc) |
| Streaming responses | SSE streamed through without a downstream timeout — see [SSE](../data-plane/streaming-and-websocket.md#server-sent-events-sse) |

```kdl
route {
    name "agent-endpoint"
    match {
        path-prefix "/a2a"
    }
    allowed-methods "POST"
    allowed-protocols "https" "h1" "h2"
    connectors {
        "agent-endpoint.internal:8080"
    }
}
```

For a complete configuration, see [Put Flow in front of an agent](put-flow-in-front-of-an-agent.md).

The agent messages and task payloads pass through unchanged — Flow routes and secures the traffic; it
does not read the delegations.

## Policies that already apply

- [Token authentication](../policies/token-auth.md) and [IP restriction](../policies/ip-restriction.md) — control who may reach the agent.
- [Rate limiting](../policies/rate-limiting.md) — cap request volume.
- [CORS](../policies/cors.md), [header](../policies/header-transform.md) and [URI](../policies/uri-transform.md) rewriting.

## The agent gateway

The agent-aware control is on the roadmap:

> **Planned:** iteration budgets and task correlation across agent delegations. See [Roadmap](../roadmap.md#gateways).

Where teams register agents for discovery and governance is the planned [Agent registry](discovery/agent-registry.md). See [Roadmap](../roadmap.md#gateways).

## See also

- [AI gateway](README.md) — the overview across LLM, MCP and A2A
- [LLM gateway](llm.md) · [MCP gateway](mcp.md)
- [Roadmap](../roadmap.md#gateways) — statuses for everything above
