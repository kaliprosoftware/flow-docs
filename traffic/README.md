# Traffic & APIs

What Flow carries. Flow is one data plane for every HTTP-based API style — REST, GraphQL, JSON-RPC,
gRPC, streaming and WebSocket — and it already carries LLM, MCP and agent traffic today, because that
traffic rides on the same protocols. Whatever the style, the request passes through the same routing,
security and observability layer.

> **New here?** Start with [Getting Started](../getting-started/README.md).
> **Want the wire-level detail** (HTTP/1.1 vs HTTP/2 vs h2c, TLS)? See [Transport](transport.md).

## What Flow carries

| Traffic / API style | Flow today | Detail |
|---|---|---|
| REST / HTTP APIs | ✅ The default — no special config | [REST APIs](rest.md) |
| GraphQL | ✅ Transparent (HTTP POST) | [Non-REST APIs](non-rest.md#graphql) |
| JSON-RPC | ✅ Transparent (HTTP POST, batches included) | [Non-REST APIs](non-rest.md#json-rpc) |
| gRPC / gRPCS | ✅ Cleartext (h2c) and TLS, unary and streaming | [Non-REST APIs](non-rest.md#grpc) |
| Server-Sent Events (SSE) | ✅ Streamed through, no downstream timeout | [Non-REST APIs](non-rest.md#server-sent-events-sse) |
| WebSocket | ⚠️ Passes through — see [Roadmap](../roadmap.md#protocols) | [Non-REST APIs](non-rest.md#websocket) |
| LLM / MCP / agent (A2A) traffic | ✅ Carried today as HTTP, SSE and JSON-RPC | [AI & agent traffic](ai-and-agents.md) |

## One layer for all of it

An API style is **how** a request is shaped; Flow's job is the same underneath. Every style above is
routed, secured and observed by the same machinery:

- **Routing** — matched by path, header or TLS SNI. See [Routing](../configuration/routing.md).
- **Security** — TLS, [token authentication](../policies/token-auth.md), [IP restriction](../policies/ip-restriction.md), [CORS](../policies/cors.md).
- **Traffic control** — [rate limiting](../policies/rate-limiting.md), [request](../policies/request-size-limit.md) and [response](../policies/response-size-limit.md) size limits, [redirects](../policies/redirect.md).
- **Transformation & caching** — [header rewriting](../policies/header-transform.md), [URI rewriting](../policies/uri-transform.md), [response caching](../policies/cache-response.md).
- **Observability** — [metrics](../operations/metrics.md), [timing headers](../policies/timing-header.md), [access logs](../policies/file-log.md).

Flow does not parse or validate the message body of any of these styles — it forwards it unchanged.
What it understands is the HTTP envelope (method, path, headers, status) and the stream framing.

## See also

- [REST APIs](rest.md) — the default HTTP/REST style
- [Non-REST APIs](non-rest.md) — GraphQL, JSON-RPC, gRPC, SSE, WebSocket
- [AI & agent traffic](ai-and-agents.md) — LLM, MCP and A2A traffic today, and the AI-aware layer on the roadmap
- [Transport](transport.md) — HTTP versions, h2c and TLS, with benchmarks
- [Configuration Reference](../configuration/README.md) — full KDL syntax
