# Examples

Complete, working KDL configs — each a real file you can download and run, not a fragment.
Every file in [`examples/`](../examples) passes `--validate-configs` as shown.

## Try one

1. Get a license file. See [Licensing](../operations/license.md).
2. Pick an example below and download it, or clone the file from `examples/`.
3. If it needs TLS, generate a certificate and key for trying it out (never use this for
   production — it's a throwaway, self-signed pair):

   ```bash
   openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
     -keyout key.pem -out cert.pem -subj "/CN=localhost"
   ```

   Run this in the same directory as the example file — the examples reference `./cert.pem`
   and `./key.pem`.
4. Point Flow at your license file (`export FLOW_LICENSE_FILE=/path/to/license.json` is the
   simplest way; see [Licensing](../operations/license.md) for the full precedence) and run:

   ```bash
   flow --config-kdl <example-file>.kdl
   ```

## The examples

[Getting started](#getting-started) · [Security](#security) · [Traffic and performance](#traffic-and-performance) · [Protocols and AI](#protocols-and-ai) · [Operations](#operations)

### Getting started

| File | What it shows | Needs |
|---|---|---|
| [`quickstart.kdl`](../examples/quickstart.kdl) | The simplest possible gateway — one route, plain HTTP, to a public backend ([httpbin.org](https://httpbin.org)). The first thing to run. | Nothing extra |
| [`tls-termination.kdl`](../examples/tls-termination.kdl) | TLS in, plain HTTP to the backend. | A cert/key pair |
| [`http-to-https.kdl`](../examples/http-to-https.kdl) | Plain HTTP [redirected](../policies/redirect.md) to HTTPS, and the HTTPS service behind it. | A cert/key pair |
| [`routing.kdl`](../examples/routing.kdl) | [Routing](../configuration/routing.md) by path prefix, path pattern, header and TLS server name. | A cert/key pair |
| [`multiple-services.kdl`](../examples/multiple-services.kdl) | A public and an internal API in one Flow, with separate listeners and rules. | A cert/key pair |

### Security

| File | What it shows | Needs |
|---|---|---|
| [`rest-api-gateway.kdl`](../examples/rest-api-gateway.kdl) | A fuller REST gateway: TLS, [token authentication](../policies/token-auth.md), [rate limiting](../policies/rate-limiting.md), and [CORS](../policies/cors.md) together on one route. | A cert/key pair, and your own identity provider to see a request succeed (every request gets `401` without one — that's the route working as designed) |
| [`access-control.kdl`](../examples/access-control.kdl) | [IP allow and deny lists](../policies/ip-restriction.md), and [request](../policies/request-size-limit.md) and [response](../policies/response-size-limit.md) size limits. | Nothing extra |
| [`token-introspection.kdl`](../examples/token-introspection.kdl) | Opaque tokens checked with an identity provider, using [token authentication](../policies/token-auth.md). | An identity provider, and your own backend |
| [`rate-limit-tiers.kdl`](../examples/rate-limit-tiers.kdl) | [Rate limits by subscription tier](../policies/rate-limiting.md), read from the caller's token. | A shared secret, and tokens signed with it |
| [`behind-a-cdn.kdl`](../examples/behind-a-cdn.kdl) | The [real client address](../configuration/system.md#real-client-ip) behind a CDN or load balancer. | Nothing extra to try it |

### Traffic and performance

| File | What it shows | Needs |
|---|---|---|
| [`load-balancing.kdl`](../examples/load-balancing.kdl) | Round robin, random and consistent hashing over several backends, with [health checks](../policies/health-checking.md). | Your own backends |
| [`several-backends.kdl`](../examples/several-backends.kdl) | One route with several [hostnames and IP addresses](../configuration/connectors.md#multiple-backends), with and without TLS, and [health checks](../policies/health-checking.md). | Your own backends |
| [`dns-discovered-upstream.kdl`](../examples/dns-discovered-upstream.kdl) | A bare-hostname connector ([DNS-discovered](../configuration/dns.md)) combined with [active health checking](../policies/health-checking.md) and a [circuit breaker](../policies/circuit-breaker.md). | Nothing extra |
| [`private-ca-backend.kdl`](../examples/private-ca-backend.kdl) | TLS to [backends](../configuration/connectors.md) signed by your own certificate authority. | Your CA certificate and service |
| [`h2c-backends.kdl`](../examples/h2c-backends.kdl) | HTTP/2 without TLS (h2c) from clients and to backends, for high throughput. | Your own h2c backends |
| [`response-caching.kdl`](../examples/response-caching.kdl) | [Response caching](../policies/cache-response.md), shared and per user. | A shared secret, and tokens signed with it |
| [`request-rewriting.kdl`](../examples/request-rewriting.kdl) | [URI rewriting](../policies/uri-transform.md), [header changes](../policies/header-transform.md) and a [correlation ID](../policies/correlation-id.md). | Nothing extra |

### Protocols and AI

| File | What it shows | Needs |
|---|---|---|
| [`grpc-gateway.kdl`](../examples/grpc-gateway.kdl) | A cleartext gRPC (h2c) gateway. See [gRPC](../data-plane/grpc.md). | Your own gRPC backend |
| [`grpcs-gateway.kdl`](../examples/grpcs-gateway.kdl) | gRPC over TLS, both hops. | A cert/key pair, and your own gRPC backend |
| [`websocket-and-sse.kdl`](../examples/websocket-and-sse.kdl) | WebSocket and server-sent events, with the [timeouts](../configuration/routes.md) long-lived connections need. | Your own backends |
| [`llm-proxy.kdl`](../examples/llm-proxy.kdl) | Applications calling a model provider through Flow, with [rate limiting](../policies/rate-limiting.md) and a [request size limit](../policies/request-size-limit.md). See [the guide](../ai-gateway/put-flow-in-front-of-an-llm.md). | A provider API key |
| [`mcp-proxy.kdl`](../examples/mcp-proxy.kdl) | An MCP server behind token authentication and rate limiting. See [the guide](../ai-gateway/put-flow-in-front-of-an-mcp-server.md). | Your own MCP server, and a shared secret |

### Operations

| File | What it shows | Needs |
|---|---|---|
| [`operational.kdl`](../examples/operational.kdl) | Operational settings together: logging, access records, real client IP, shutdown timeout, health checks, circuit breaker and size limits. | A cert/key pair, and `/tmp/flow-logs` created |
| [`metrics-enabled.kdl`](../examples/metrics-enabled.kdl) | A working gateway with the [Prometheus metrics endpoint](../operations/metrics.md) secured with TLS, bearer-token auth, and a source CIDR allowlist. | A cert/key pair, and `FLOW_METRICS_TOKEN` set |
| [`maintenance-mode.kdl`](../examples/maintenance-mode.kdl) | [Request termination](../policies/request-termination.md): close a route, or preview the maintenance answer with a header. | Nothing extra |

Most examples route to [httpbin.org](https://httpbin.org), a public echo service — enough to see
real traffic flow without standing up a backend first. Swap `connectors` for your own service
whenever you're ready. The gRPC examples are the exception: httpbin doesn't speak gRPC, so
those use a placeholder backend address instead.

## Related

- [Getting started](README.md) — a guided walkthrough of your first config
- [Configuration](../configuration/README.md) — the full KDL reference
- [Policies](../policies/README.md) — every policy, with its own reference page
