# REST APIs

REST is Flow's default. A REST API addresses resources by URL path and acts on them with HTTP methods
(`GET`, `POST`, `PUT`, `PATCH`, `DELETE`); that is ordinary HTTP, so Flow carries it with **no special
configuration** — a route to a backend is all it takes.

> **New here?** Start with [Traffic & APIs](README.md) for the overview, or [Getting Started](../getting-started/README.md).
> For a complete, runnable REST config, see [`examples/rest-api-gateway.kdl`](../examples/rest-api-gateway.kdl) in [Examples](../getting-started/examples.md).

## How Flow handles a REST request

Flow reads the **HTTP envelope** — method, path, headers, status — and forwards the body unchanged. For
each request it:

1. **Matches a route** by path (and optionally host or header), then scores the best match. See [Routing](../configuration/routing.md).
2. **Checks the method** against the route's `allowed-methods`; a method the route does not allow is refused.
3. **Applies policies** — authentication, rate limiting, header rewriting, size limits, caching.
4. **Forwards** the request to the selected backend and streams the response back.

The JSON (or other) body is never parsed or validated — it passes through byte-for-byte.

```kdl
route {
    name "users-api"
    match {
        path-prefix "/api/v1/users"
    }
    allowed-methods "GET" "POST" "PUT" "PATCH" "DELETE"
    connectors {
        "users-backend.internal:8080"
    }
}
```

## What applies to a REST route

Each of these is owned by its own page; a REST route uses them like any other HTTP route:

| Concern | Where |
|---|---|
| Path matching, prefixes, regex, scoring | [Routing](../configuration/routing.md) |
| Allowed methods per route | [Routing](../configuration/routing.md), [Configuration](../configuration/README.md) |
| Request / response header rewriting | [Header transform](../policies/header-transform.md) |
| Path / URI rewriting | [URI transform](../policies/uri-transform.md) |
| Request and response body size limits | [Request size limit](../policies/request-size-limit.md), [Response size limit](../policies/response-size-limit.md) |
| Caching GET responses | [Response caching](../policies/cache-response.md) |
| Redirects (HTTPS enforcement, moved paths, version moves) | [Redirect](../policies/redirect.md) |
| Error responses Flow returns (4xx / 5xx) | [How Flow Behaves](../operations/behavior.md) |
| Throughput and latency | [Performance](../performance/README.md) |

## What's coming for REST

Flow forwards REST bodies untouched today. Deeper, REST-aware handling is on the roadmap:

> **Planned:** request and response **body transformation** (bodies pass through unchanged today). See [Roadmap](../roadmap.md#transformation-and-caching).

> **Planned:** request validation against an **OpenAPI schema**. See [Roadmap](../roadmap.md#security-and-authentication).

> **Evaluating:** **gRPC transcoding** — letting REST and JSON clients call gRPC backends through Flow. See [Roadmap](../roadmap.md#protocols).

## See also

- [Traffic & APIs](README.md) — overview of everything Flow carries
- [Non-REST APIs](non-rest.md) — GraphQL, JSON-RPC, gRPC, SSE, WebSocket
- [Transport](transport.md) — HTTP versions, h2c and TLS
- [Configuration Reference](../configuration/README.md) — full KDL syntax
