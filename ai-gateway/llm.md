# LLM gateway

Flow **carries LLM traffic today**. LLM provider APIs are HTTPS, with Server-Sent Events (SSE) for
streaming responses — protocols Flow already handles — so you can put Flow in front of an LLM provider
now and get routing, TLS, authentication, rate limiting and CORS over that traffic.

The **AI-aware control layer** on top (token budgets, model routing, provider failover, AI response
caching, guardrails) is the LLM gateway on the roadmap; see the callouts below.

> **New here?** Start with [What Flow carries](../data-plane/what-flow-carries.md). For the streaming details, see [Server-Sent Events](../data-plane/streaming-and-websocket.md#server-sent-events-sse).

## Carried today

| What | How |
|---|---|
| Routing to one or more LLM providers | by path, header or SNI — see [Routing](../configuration/routing.md) |
| TLS to the provider | terminate and originate — see [TLS and HTTP/2](../data-plane/tls-and-http2.md) |
| Streaming responses | SSE streamed through without a downstream timeout — see [SSE](../data-plane/streaming-and-websocket.md#server-sent-events-sse) |

```kdl
route {
    name "llm-provider"
    match {
        path-prefix "/v1"
    }
    allowed-methods "GET" "POST"
    allowed-protocols "https" "h1" "h2"
    connectors {
        "llm-provider.example.com:443" tls-sni="llm-provider.example.com"
    }
}
```

For a complete configuration, see [Put Flow in front of an LLM provider](put-flow-in-front-of-an-llm.md).

The prompt and the model output pass through unchanged — Flow routes and secures the traffic; it does
not read or rewrite the AI payload.

## Policies that already apply

- [Token authentication](../policies/token-auth.md) and [IP restriction](../policies/ip-restriction.md) — control who may call the provider.
- [Rate limiting](../policies/rate-limiting.md) — cap request volume (per-request, not per-token).
- [CORS](../policies/cors.md) — for browser callers.
- [Header](../policies/header-transform.md) and [URI](../policies/uri-transform.md) rewriting.

## The LLM gateway

The AI-aware control that understands LLM traffic is on the roadmap:

> **Planned:** token-aware rate limiting and spend limits, model routing, provider failover, and AI response caching. See [Roadmap](../roadmap.md#gateways).

Model governance — which models an organization has and who may use them — is the planned [Model Catalogue](discovery/model-catalogue.md). See [Roadmap](../roadmap.md#gateways).

## See also

- [AI gateway](README.md) — the overview across LLM, MCP and A2A
- [MCP gateway](mcp.md) · [Agent gateway](agents.md)
- [Roadmap](../roadmap.md#gateways) — statuses for everything above
