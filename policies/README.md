# Policies

> **New here?** Start with [Getting Started](../getting-started/README.md) or [Technical Overview](../getting-started/technical-overview.md)
> **Making a decision?** See [Choose your setup](../data-plane/choose-your-setup.md)
> **Know what to expect?** See [How Flow Behaves](../operations/behavior.md)
> **Looking for something specific?** [TLS and HTTP/2](../data-plane/tls-and-http2.md) • [Configuration Reference](../configuration/README.md) • [Routing](../configuration/routing.md) • [Performance](../performance/README.md)
> **Want a complete config?** [`examples/rest-api-gateway.kdl`](../examples/rest-api-gateway.kdl) combines several policies on one route — see [Examples](../getting-started/examples.md)

Flow has four kinds of policy attachment:

- **`path-control` filters** — declared in a `path-control` block on a service or route; inspect or rewrite traffic as it passes through.
- **Route-level blocks** — declared directly on a `route` (e.g. `cache-response`); apply only to that route.
- **Load balancer features** — declared inside `load-balance` on a connector (e.g. `circuit-breaker`, `health-check`); gate which backends receive requests.
- **`logging` filters** — declared in a `logging` block on a service or route (e.g. `file-log`); run after the response is complete, observing it without changing it.

## All policies and features

All 16, grouped by purpose. The **Declared in** column shows which block each goes in; attachment scope
and the request phases are detailed in [Where policies attach](#where-policies-attach) and
[The three phases](#the-three-phases) below.

### Security

| Policy / feature | Declared in | What it does |
|---|---|---|
| [Token authentication](token-auth.md) | `path-control` | Verify a bearer/cookie/query token — JWT (JWKS or static key) or opaque token via RFC 7662 introspection |
| [IP restriction](ip-restriction.md) | `path-control` | Allow or block requests by source IP (CIDR ranges) |
| [CORS](cors.md) | `route` or service block | Let browser applications on other origins call the route: answers preflight requests itself and adds the `Access-Control-*` headers |

### Traffic control

| Policy / feature | Declared in | What it does |
|---|---|---|
| [Rate limiting](rate-limiting.md) | `path-control` | Cap request rates — per IP, per client, per URI, or per custom dimension |
| [Request size limit](request-size-limit.md) | `path-control` | Reject request bodies over a size limit (`413`), by declared length or as the body streams |
| [Response size limit](response-size-limit.md) | `path-control` | Refuse or cut off responses over a size limit, to stop bulk data extraction through one call |
| [Redirect](redirect.md) | `path-control` | Answer with an HTTP redirect without calling the upstream: http to https, a moved API or site, a retired path |
| [Request termination](request-termination.md) | `path-control` | Return a fixed response immediately without calling the upstream (maintenance mode, deprecated endpoints, kill switch) |

### Transformation

| Policy / feature | Declared in | What it does |
|---|---|---|
| [Header transform](header-transform.md) | `path-control` | Remove headers by regex and/or set headers on the upstream request or the response |
| [URI transform](uri-transform.md) | `path-control` | Rewrite the path and query string sent to the backend (prefix strip, regex rewrite, query param edits), without changing the client's own request |

### Resilience and caching

| Policy / feature | Declared in | What it does |
|---|---|---|
| [Health checking](health-checking.md) | `load-balance` on a connector | Active (synthetic HTTP probes) and passive (circuit breaking) backend failure detection — use one or both |
| [Circuit breaker](circuit-breaker.md) | `load-balance` on a connector | Trips a backend when its error rate exceeds a threshold, recovers automatically (the passive side of health checking) |
| [Cache response](cache-response.md) | `route` block | Cache upstream responses in memory; serve hits without contacting the backend |

### Observability

| Policy / feature | Declared in | What it does |
|---|---|---|
| [File-log](file-log.md) | `logging` block | Write one JSON line per request — status, timing, bytes, and named header/query captures — to a file, stdout, or stderr |
| [Correlation ID](correlation-id.md) | `path-control` | Inject or preserve a correlation ID; propagate to upstream; optionally echo in response |
| [Timing header](timing-header.md) | `path-control` | Add upstream and total latency timing headers to the response |

## Where policies attach

Flow has four attachment points. Each one controls a different scope:

| Attachment | Block | Scope | Policies |
|---|---|---|---|
| `path-control` at service level | `services { MyGateway { path-control { … } } }` | Every request this service handles | `ip-restriction`, `rate-limit`, `token-auth`, `request-size-limit`, `response-size-limit`, `request-termination`, `redirect`, `correlation-id`, `header-transform`, `uri-transform`, `timing-header` |
| `path-control` at route level | `route { path-control { … } }` | Requests matching that route only — service-level runs first | Same set as above |
| Route-level block | `route { cache-response { … } }` | Requests matching that route only — outside `path-control` | `cache-response`, `cors` (also valid at service level) |
| `logging` at service or route level | `services { MyGateway { logging { … } } }` / `route { logging { … } }` | Every request (service level) or that route's requests (route level) — both run if both are declared | `file-log` |
| `load-balance` on a connector | `connectors { load-balance { … } }` | Backend selection for all routes using that connector | `circuit-breaker`, `health-check` |

### Path-control (service and route level)

`path-control` filters can sit at the **service** level — applying to every request the service
handles — or on an individual **route**. Service-level filters run first.

```kdl
services {
    MyGateway {
        // Applies to every route in this service
        path-control {
            request-filters {
                filter kind="ip-restriction" deny="192.168.0.0/16"
            }
        }

        routes {
            route {
                name "api"
                match {
                    path-prefix "/api"
                }
                ...
                // Applies only to this route
                path-control {
                    upstream-request {
                        filter kind="header-transform" {
                            upsert {
                                header name="x-api-key" value="secret"
                            }
                        }
                    }
                }
            }
        }
    }
}
```

### Route-level blocks

`cache-response` is placed directly on a `route`, outside any `path-control` block. It applies
to requests matching that route only and cannot be placed at the service level.

```kdl
route {
    name "api-v1"
    match {
        path-prefix "/api/v1"
    }
    connectors {
        "10.0.0.5:8080"
    }
    cache-response {
        ttl-secs 60
    }
}
```

### Connector-level (load-balance)

`circuit-breaker` and `health-check` live inside a `load-balance` block on a **connector** —
not on a route or service. They decide which backends can receive a request, after the
`request-filters` have let it through.

```kdl
connectors {
    load-balance {
        selection "RoundRobin"
        health-check "Active"
        circuit-breaker {
            error-threshold-pct 50
            window-secs 60
        }
    }
    "10.0.0.1:3000"
    "10.0.0.2:3000"
}
```

## Wrong-phase errors

Placing a policy in a phase it does not support is a configuration error. Flow catches it at startup — **before serving any traffic** — and refuses to start.

For example, putting `token-auth` in `upstream-response` produces an error like:

```
filter 'token-auth' is not valid in upstream-response — place it in request-filters
```

The fix is always to move the filter to a block it supports. [The three phases](#the-three-phases) shows which filters each phase accepts. A filter placed in a phase it does not support will always be rejected.

**This is enforced at load, not at request time.** A misconfigured policy cannot silently pass traffic through or apply to the wrong requests — the process will not start until the config is corrected.

## The three phases

Every policy runs in one of three phases. The phase is chosen by the block you put the filter
in, not by the filter itself.

| Block | When it runs | What it can do |
|---|---|---|
| `request-filters` | On the incoming request, before it is routed to an upstream | **Reject** the request (block, rate limit) |
| `upstream-request` | Just before the request is sent to the backend | Rewrite **request** headers |
| `upstream-response` | When the response comes back from the backend | Rewrite **response** headers |

Note that some policies work in more than one phase. `header-transform` works in both
`upstream-request` and `upstream-response` — the block you place it in decides whether it acts
on the request or the response. `correlation-id`
spans all three phases: declare it in `request-filters` and it automatically runs in
`upstream-request` (to propagate the ID) and, when `echo-downstream=true`, in `upstream-response`
(to include the ID in the response). You do not declare it in the other phase blocks — one
declaration covers all three.

Which filter runs in which phase:

| Phase | Filters |
|---|---|
| `request-filters` | [token-auth](token-auth.md), [ip-restriction](ip-restriction.md), [rate-limit](rate-limiting.md), [request-size-limit](request-size-limit.md), [request-termination](request-termination.md), [redirect](redirect.md), [correlation-id](correlation-id.md) |
| `upstream-request` | [header-transform](header-transform.md), [uri-transform](uri-transform.md), [correlation-id](correlation-id.md) (propagates automatically) |
| `upstream-response` | [header-transform](header-transform.md), [response-size-limit](response-size-limit.md), [timing-header](timing-header.md), [correlation-id](correlation-id.md) (when `echo-downstream=true`) |

## Filter syntax

Every filter is a `filter` node with a `kind` and its options as attributes:

<!-- check-docs: skip -->
```kdl
filter kind="<policy-name>" option="value" other-option=123
```

## Order

Filters run in the order you write them, the service's before the route's, and the first one that rejects a request ends it. Flow checks the order when it starts. [Policy order](order.md) has the full sequence, a good default order, and what Flow refuses.
