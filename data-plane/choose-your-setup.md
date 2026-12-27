# Choose your setup

> **New here?** Start with [Getting Started](../getting-started/README.md) or [Technical Overview](../getting-started/technical-overview.md)
> **Know what to expect?** See [How Flow Behaves](../operations/behavior.md)
> **Looking for something specific?** [TLS and HTTP/2](tls-and-http2.md) • [Configuration Reference](../configuration/README.md) • [Routing](../configuration/routing.md) • [Performance](../performance/README.md)

Which protocols, load balancing, policies and routes suit your setup? Each section answers one question, with a table to choose from.

## Which Protocol Should I Use?

Decide by who can see the traffic on each hop, then by what your backends support:

| Clients connect over | Backends are on | Listener | Connector |
|---|---|---|---|
| The internet | A network you do not control | `cert-path`, `key-path`, `offer-h2=true` | `tls-sni="<name>" proto="h2-or-h1"` |
| The internet | A trusted internal network | `cert-path`, `key-path`, `offer-h2=true` | `proto="h2-only" allow-h2c=true` |
| A trusted internal network | The same network, and support HTTP/2 | `offer-h2=true` | `proto="h2-only" allow-h2c=true` |
| A trusted internal network | The same network, and support only HTTP/1.1 | No attributes | No attributes |

> **Security:** use cleartext only on networks you fully control and trust: isolated, with no untrusted users or devices and no traffic of other tenants. If in doubt, use TLS.

For how each protocol works, see [TLS and HTTP/2](tls-and-http2.md). For the throughput of each combination, see [Performance](../performance/README.md#choosing-an-upstream-configuration).

---

## Which Load Balancing Strategy Should I Use?

Choose based on your backend topology and traffic pattern.

### Round-Robin

- **How it works**: Distribute requests evenly across backends in a repeating cycle
- **Best for**: Homogeneous backends with equivalent capacity and latency
- **Sticky sessions**: No — each request goes to the next backend
- **Configuration**: `selection "RoundRobin"` (default)

### Random

- **How it works**: Randomly pick a backend for each request
- **Best for**: Rough load distribution when you don't care about perfect balance
- **Sticky sessions**: No
- **Configuration**: `selection "Random"`

### Consistent Hashing (FNV or Ketama)

- **How it works**: Hash the path, or the client address and the path, so that the same input goes to the same backend
- **Best for**: Backends that keep their own cache or state for each path
- **Sticky sessions**: Per path. With `SourceAddrAndUriPath`, the same client gets the same backend for the same path, and can get another backend for another path.
- **Which hash function**: 
  - **FNV** (Fowler–Noll–Vo): General purpose, faster
  - **Ketama**: Used by memcached, if you're already using Ketama elsewhere
- **What gets hashed**: `key="UriPath"` or `key="SourceAddrAndUriPath"`. Behind a load balancer or CDN, tell Flow where to find the client's address: see [Real client IP](../configuration/system.md#real-client-ip).
- **Configuration**: `selection "Ketama" key="UriPath"`, or the same with `"FNV"`. `key` is required.

### Considerations

- **Uneven backend capacity**: Every backend address gets the same share, so use backends of the same size in one route.
- **Failed backends**: Every strategy keeps sending requests to a failed backend until something takes it out. See [How Should I Handle Backend Failures?](#how-should-i-handle-backend-failures)

See [Configuration Reference](../configuration/README.md) for syntax.

---

## How Should I Handle Backend Failures?

| Scenario | Use |
|---|---|
| A backend crashes or becomes unreachable | [Active health checking](../policies/health-checking.md#active-health-checking) |
| A backend is up but returns errors | [Circuit breaker](../policies/circuit-breaker.md) |
| Both can happen | Both together |
| Your orchestrator removes failed backends, for example Kubernetes from DNS | Neither |

---

## Which Policies Should I Use?

Policies are filters that run on requests (rate limiting, IP restriction, authentication) or responses (header rewriting, timing injection). Apply them per route or per service. See [Policies](../policies/README.md) for where each attaches and in what order they run.

| You want to | Use |
|---|---|
| Verify a bearer, cookie, or query token | [Token authentication](../policies/token-auth.md) |
| Cap request rates, or enforce fair use per client | [Rate limiting](../policies/rate-limiting.md) |
| Allow or block source IP ranges | [IP restriction](../policies/ip-restriction.md) |
| Add, change, or strip headers | [Header transform](../policies/header-transform.md) |
| Rewrite the path/query sent to the backend without changing the client's URL | [URI transform](../policies/uri-transform.md) |
| Trace a request across services | [Correlation ID](../policies/correlation-id.md) |
| See latency per response | [Timing header](../policies/timing-header.md) |
| Answer immediately without calling the backend (maintenance, kill switch) | [Request termination](../policies/request-termination.md) |
| Send callers to a new address (http to https, a moved API or site) | [Redirect](../policies/redirect.md) |
| Reject uploads over a size limit | [Request size limit](../policies/request-size-limit.md) |
| Stop one call returning more data than expected (bulk extraction) | [Response size limit](../policies/response-size-limit.md) |
| Serve repeated requests from memory | [Cache response](../policies/cache-response.md) |
| Let a browser application on another origin call your API | [CORS](../policies/cors.md) |

---

## How Should I Structure My Routes?

Routes match incoming requests and select a backend. Matching is based on path, headers, or SNI, and Flow picks the most specific match. See [Routing](../configuration/routing.md) for the matchers, how to combine them with `all` and `any`, and the scoring rules.

| Situation | Match on |
|---|---|
| Simple APIs | `path-prefix` |
| Pattern-based paths | `path-regex` |
| Multi-tenant | `header` (for example a tenant ID), usually together with a path |
| Virtual hosting | `sni` or `sni-suffix` |
| Complex routing | `all` and `any` combinations; let scoring settle precedence |

---

## How Should I Handle TLS Certificates?

| You want to | Use |
|---|---|
| Serve HTTPS to clients | `cert-path` and `key-path` on the [listener](../configuration/listeners.md) |
| Use TLS to a backend | `tls-sni` on the [connector](../configuration/connectors.md#protocol-and-tls) |
| Trust a private CA for one backend | `ca-cert-path` on the connector |
| Trust a private CA for all backends | `ca-file` in the [`system` block](../configuration/system.md) |

## Next steps

- [Guides](README.md#guides): complete configurations to copy
- [How Flow Behaves](../operations/behavior.md): errors, limits and restarts
- [Roadmap](../roadmap.md): what is available and what is planned
