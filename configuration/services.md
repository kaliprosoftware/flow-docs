> **Configuration:** [Index](README.md) • [system](system.md) • [Services](services.md) • [Listeners](listeners.md) • [Routes](routes.md) • [Connectors](connectors.md) • [Routing](routing.md) • [DNS](dns.md) • [CLI](cli.md)

# `services` block

`services` is one of the two top-level blocks (the other is [`system`](system.md)). Each
**named child** of `services` is an independent proxy service: its own sockets, its own routing
table, its own connection pools to backends. Services do not share configuration or connections
with one another — two services pointing at the same backend keep separate pools.

Run more than one service when you need different listeners to behave differently — for example
a cleartext-h2c internal service and a TLS public service in the same process (see
[cleartext HTTP/2 and TLS cannot share a service](listeners.md#two-rules-to-know)).

<!-- check-docs: skip -->
```kdl
services {
    Example1 {
        // ── service-level settings ──
        route-cache-dynamic-capacity 10000
        keepalive-timeout-secs 60

        // ── the blocks that make up a service ──
        listeners {           // where clients connect
            "0.0.0.0:8080"
        }
        routes {              // how requests are matched and where they go
            route { ... }
        }
        path-control { ... }  // optional: filters applied to every route
        cors { ... }          // optional: CORS policy for the whole service
        forwarded { ... }     // optional: X-Forwarded-* control (default: all on)
    }
}
```

## The blocks inside a service

A service is a container. Each block below has its own page with the full reference; this is
what each one is for and how they fit together.

| Block | Required | Purpose | Reference |
|---|---|---|---|
| `listeners` | **yes** | The sockets the service accepts client connections on — the bind address, TLS, and whether HTTP/2 is offered. | [Listeners](listeners.md) |
| `routes` | **yes** | The service's routing table: one `route` per rule, each with a `match`, the methods and protocols it accepts, and the `connectors` it forwards to. | [Routes](routes.md) · [Routing](routing.md) |
| `connectors` | **yes** (inside each route) | The backends a route forwards to, with load balancing, discovery, health checking, circuit breaking and upstream TLS. Declared *inside* a `route`, not directly under the service. | [Connectors](connectors.md) |
| `path-control` | no | Request/response filters (policies). At the **service** level they apply to every route; a route can also declare its own. | [Policies](../policies/README.md) |
| `cors` | no | Cross-origin policy. Set once on the service, or per route. | [CORS](../policies/cors.md) |
| `forwarded` | no | Which `X-Forwarded-*` headers Flow writes upstream, and whether it strips forged incoming ones. | [Forwarded headers](system.md#forwarded-headers-written-to-upstream) |

A minimal service is just `listeners` + `routes` (and each route needs `connectors`); everything
else is optional. How often each item may appear is in the
[cardinality table](README.md#how-many-times-can-each-item-appear).

## Service-level settings

These are set directly on the service, alongside its blocks.

| Setting | Default | Meaning |
|---|---|---|
| `route-cache-dynamic-capacity` | 10000 | Max entries in this service's dynamic route cache. Only routes with regex or complex matchers use this cache — prefix-only routes use a separate static index. Increase if you have a large number of distinct request paths and observe cache evictions in the metrics. For most deployments the default is sufficient. |
| `keepalive-timeout-secs` | 60 | How long an idle **downstream** (client) H1 connection is held open waiting for the next request. `0` means no cap — defer entirely to the client's `Keep-Alive` header. No effect on H2 connections. |
| `forwarded` | all on | Which `X-Forwarded-*` headers Flow writes to the upstream, and whether it strips forged incoming ones. See [Forwarded headers written to upstream](system.md#forwarded-headers-written-to-upstream). |

> **Service names must be unique**, and each name is carried to runtime — it appears in the
> debug `Route matched` log and is the `service` label on metrics. See the
> [`name` rules for routes](routes.md#name-required) for the naming convention routes follow
> within a service.
