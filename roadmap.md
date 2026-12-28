# Roadmap

This is the one place that states what Flow can do today and what is planned. Other pages describe how things behave and link here for status.

Flow is a licensed product: running it requires a valid license file. See [Licensing](operations/license.md).

Flow is a high-performance API gateway today. The planned direction is an LLM gateway, then an MCP gateway, an agent gateway, model management, and registries for MCP servers, agents, and skills. Each builds on the same foundation: the routing, security, and observability below.

**Statuses**

| Status | Meaning |
|---|---|
| Available | Shipped and supported. |
| Preview | Shipped, usable, and may change before it is final. |
| Planned | On the roadmap, not yet shipped. Dates are not committed. |
| Evaluating | Being assessed. It may become Planned, and there is no commitment to build it. |

For what changed in each build, see the [Changelog](changelog.md).

## Gateways

| Capability | Status | Notes |
|---|---|---|
| API gateway | Available | Routing, load balancing, authentication, rate limiting, transformation, caching, and observability — the foundation for everything below. Further API gateway capabilities are marked Planned in the sections below. |
| LLM gateway | Planned | Flow carries LLM traffic today ([LLM gateway](ai-gateway/llm.md)); planned: token-aware rate limiting and spend limits, guardrails, model routing, provider failover, AI response caching. |
| Model management | Planned | [Model catalogue](ai-gateway/discovery/model-catalogue.md) — the organization's central list of the models it has purchased, with control over which teams and people may use which, and a record of how much each has used. Routing, failover, spend limits and rate limits refer to it. |
| MCP gateway | Planned | Flow carries MCP traffic today ([MCP gateway](ai-gateway/mcp.md)), with [rate limits per tool](ai-gateway/put-flow-in-front-of-an-mcp-server.md) for clients that use MCP 2026-07-28 or later; planned: tool-level access control, MCP-aware guardrails. |
| MCP server registry | Planned | [MCP registry](ai-gateway/discovery/mcp-registry.md) — where teams register their MCP servers for discovery and governance. |
| Agent gateway | Planned | Flow carries agent (A2A) traffic today ([Agent gateway](ai-gateway/agents.md)); planned: iteration budgets and task correlation across agent delegations. |
| Agent registry | Planned | [Agent registry](ai-gateway/discovery/agent-registry.md) — where teams register their agents for discovery and governance. |
| Skills registry | Planned | [Skills registry](ai-gateway/discovery/skills-registry.md) — discover and govern the skills available across your platform. |

## Routing and load balancing

| Capability | Status | Notes |
|---|---|---|
| Routing by path, header, or TLS SNI | Available | [Routing](configuration/routing.md) |
| Load balancing (round-robin, random, consistent hashing) | Available | [Configuration](configuration/README.md) |
| Hostname upstreams with background DNS refresh | Available | [DNS Resolution](configuration/dns.md) |
| DNS refresh that follows the record TTL | Planned | The interval is fixed today. |
| Active health checking | Available | [Health checking](policies/health-checking.md) |
| Circuit breaking | Available | [Circuit breaking](policies/circuit-breaker.md) |
| Weighted and canary traffic splitting | Planned | |
| Traffic mirroring to a shadow upstream | Planned | |

## Protocols

| Capability | Status | Notes |
|---|---|---|
| HTTP/1.1 and HTTP/2, client side and upstream | Available | [TLS and HTTP/2](data-plane/tls-and-http2.md) |
| Cleartext HTTP/2 (h2c) to upstreams | Available | [TLS and HTTP/2](data-plane/tls-and-http2.md) |
| gRPC over cleartext HTTP/2 (unary and streaming) | Available | [gRPC](data-plane/grpc.md) |
| gRPC over TLS from clients (TLS terminated at Flow) | Available | [gRPC](data-plane/grpc.md#every-combination-of-tls) |
| gRPC over TLS to the backend | Available | [gRPC](data-plane/grpc.md#every-combination-of-tls) |
| gRPC-native error responses for errors Flow produces | Available | [gRPC](data-plane/grpc.md#errors-flow-produces-on-a-grpc-route) |
| gRPC-Web (browser clients calling gRPC backends) | Planned | |
| gRPC health checking for backends | Planned | Active health checks send an HTTP request today. A backend that reports health only through the standard gRPC health service cannot be probed. See [Health checking](policies/health-checking.md). |
| Event-aware policies for SSE and NDJSON streams | Planned | Policies see the request and the response headers today, not the individual events or lines of a stream. See [Streaming and WebSocket](data-plane/streaming-and-websocket.md). |
| PROXY protocol (real client address from a TCP load balancer) | Planned | Flow uses the connection's peer address, an `X-Forwarded-For` header or a named header today. See [Real client IP](configuration/system.md#client-address-behind-a-tcp-load-balancer). |
| Server-Sent Events (SSE) | Available | [Streaming and WebSocket](data-plane/streaming-and-websocket.md) |
| WebSocket passthrough | Preview | Works with the WebSocket client built into Node.js. See [Streaming and WebSocket](data-plane/streaming-and-websocket.md). |
| HTTP/3 (QUIC) | Planned | |
| gRPC transcoding (REST and JSON clients calling gRPC backends) | Evaluating | |

## Security and authentication

| Capability | Status | Notes |
|---|---|---|
| TLS termination and upstream TLS | Available | [Configuration](configuration/README.md) |
| Token authentication (JWT and opaque tokens) | Available | [Token authentication](policies/token-auth.md) |
| IP and CIDR restriction | Available | [IP restriction](policies/ip-restriction.md) |
| API-key authentication | Planned | |
| OAuth2 / OIDC authorization code flow | Planned | |
| External authorization (forward-auth, OPA) | Planned | |
| mTLS with client certificates, both directions | Planned | |
| Forwarding verified identity as upstream headers | Planned | |
| Request validation against an OpenAPI schema | Planned | |
| Injection and bot protection, JSON and XML threat limits | Planned | |

## Traffic control

| Capability | Status | Notes |
|---|---|---|
| Rate limiting per instance (global, per IP, per URI, per client, claim-based tiers) | Available | [Rate limiting](policies/rate-limiting.md) |
| Rate limiting shared across Flow instances | Planned | Limits are per instance today. |
| Quotas (daily and monthly caps) | Planned | |
| Request termination (fixed status, maintenance responses) | Available | [Request termination](policies/request-termination.md) |
| Redirects (HTTPS enforcement, moved hosts, paths and API versions) | Available | [Redirect](policies/redirect.md) |
| CORS handling (preflight, allowed origins, credentials) | Available | [CORS](policies/cors.md) |
| Request size limit (HTTP/1.1 and HTTP/2 bodies) | Available | [Request size limit](policies/request-size-limit.md) |
| Response size limit | Available | [Response size limit](policies/response-size-limit.md) |
| gRPC and WebSocket message size limits | Planned | |

## Transformation and caching

| Capability | Status | Notes |
|---|---|---|
| Request and response header rewriting | Available | [Header transform](policies/header-transform.md) |
| Correlation ID | Available | [Correlation ID](policies/correlation-id.md) |
| Response caching (in memory, per instance) | Available | [Response caching](policies/cache-response.md) |
| URI and path rewriting | Available | [URI transform](policies/uri-transform.md) |
| Request and response body transformation | Planned | Bodies pass through unchanged today. |

## Observability

| Capability | Status | Notes |
|---|---|---|
| Timing headers | Available | [Timing header](policies/timing-header.md) |
| Prometheus metrics endpoint | Available | [Metrics](operations/metrics.md) |
| Per-backend and per-policy metrics | Planned | Includes cache hit and miss counters and authentication failures |
| Published figures for Flow's own added latency | Available | [Performance](performance/README.md#flows-own-added-latency) |
| TLS, authentication (basic/bearer), and a source CIDR allowlist for the metrics endpoint | Available | [Metrics](operations/metrics-security.md#securing-the-endpoint) |
| mTLS client-cert verification for the metrics endpoint | Planned | |
| Structured per-request access logs (file, stdout, stderr) | Available | [File-log](policies/file-log.md) |
| Structured access logs to external sinks (HTTP, Kafka, syslog) | Planned | |
| OpenTelemetry tracing | Planned | |
| Log masking for secrets and personal data | Planned | |

## Control plane

| Capability | Status | Notes |
|---|---|---|
| Every Flow instance in one place, with its state and version | Preview | [Control plane](control-plane/README.md) |
| Request counts per hour and day, with a page, CSV and an API | Preview | [Request counts](control-plane/request-counts.md) |
| Checking a Flow configuration file, on a page and through the API | Preview | [Check a configuration](control-plane/check-a-configuration.md) |
| Storing request counts in a database | Planned | They are kept in memory today. |
| Sending configuration to Flow instances | Planned | Each instance loads its own configuration file today. |
| Operator sign-in | Planned | |

## Operations

| Capability | Status | Notes |
|---|---|---|
| Single configuration file with validation before start | Available | [CLI](configuration/cli.md) |
| Zero-downtime upgrade | Available | [Zero-downtime upgrades](operations/upgrades.md) |
| Reload configuration without replacing the process | Planned | A configuration change needs a restart or an upgrade today. See [Configuration changes](operations/behavior.md#configuration-changes). |
| TLS certificate rotation without replacing the process | Planned | Listener certificates are read at startup. See [Configuration changes](operations/behavior.md#configuration-changes). |
| Exit as soon as connections drain on shutdown | Planned | Flow waits the whole shutdown timeout today. See [Operations](operations/README.md#stopping-flow). |
