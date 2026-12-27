> **Configuration:** [Index](README.md) • [system](system.md) • [Services](services.md) • [Listeners](listeners.md) • [Routes](routes.md) • [Connectors](connectors.md) • [Routing](routing.md) • [DNS](dns.md) • [CLI](cli.md)

# Routes

Each `route` has a `name`, a `match` block, the methods and protocols it accepts, and the
connectors it forwards to.

```kdl
routes {
    route {
        name "echo"                     // required, unique within the service
        match {
            path-prefix "/echo"
        }

        allowed-methods "GET" "PUT" "PATCH" "DELETE" "HEAD" "OPTIONS"
        allowed-protocols "http" "https" "h1" "h2"

        connectors {
            ...
        }
        path-control { ... }            // optional, per-route
        cache-response { ... }          // optional, per-route — see Cache response policy
        downstream-read-timeout "None"  // optional — "None" or positive integer (seconds)
        downstream-write-timeout 30     // optional — positive integer (seconds)
    }
}
```

**All routes must live in a single `routes { }` block.** A service has one `routes` block
containing many `route` entries — not several `routes` blocks. Writing two is rejected at
load (see [How many times can each item appear?](README.md#how-many-times-can-each-item-appear)).

### `name` (required)

Every route must have a `name`. It identifies the route, and a missing or invalid name stops
Flow from starting.

```kdl
route {
    name "orders-read"
    match {
        path-prefix "/orders"
    }
    ...
}
```

| Rule | Detail |
|---|---|
| Characters | Lowercase letters, digits, `_`, `.` and `-` |
| First character | A lowercase letter or a digit |
| Length | 1 to 63 characters |
| Uniqueness | Unique **within its service**. Two routes in one service with the same name are rejected, and the error names the line of the first one. The same name may be used in different services. |
| Reserved | `unmatched` |

Service names must also be unique: two services with the same name are rejected at load.

Example error:

```
route name "orders" is already used by another route in this service
(first defined at line 8); route names must be unique within a service
```

Choose names that describe the route's purpose (`orders-read`, `checkout`, `static-assets`).
Renaming a route later is a config change like any other.

### `allowed-methods` (required)

Every route must list the HTTP methods it accepts. If no matching route
allows the request's method, Flow answers **405**. Method names are case-insensitive. Only the nine standard
methods can be listed: see [Methods](routing.md#methods).

### `allowed-protocols` (required)

Every route must list at least one of these. Each request falls into **exactly one** of them:

| Value | The request is… |
|---|---|
| `h2` | HTTP/2, over TLS or in cleartext (h2c) |
| `https` | HTTP/1.x over TLS |
| `h1` | plain (cleartext) HTTP/1.1 |
| `http` | plain (cleartext) HTTP other than 1.1, such as HTTP/1.0 |
| `grpc` | a **gRPC** call from a cleartext HTTP/2 client (declared by you, see below) |
| `grpcs` | a **gRPC** call from a TLS HTTP/2 client (declared by you, see below) |

Because the values do not overlap, `http` alone does **not** admit ordinary plain HTTP/1.1
requests; list `h1` for those.

| To accept… | List |
|---|---|
| Plain HTTP/1.1 requests | `"h1"` |
| HTTP/1.1 over TLS | `"https"` |
| HTTP/2 (TLS or cleartext) | `"h2"` |
| Every kind of request | `"http" "https" "h1" "h2"` |

A request whose kind is not listed is rejected: with **426 Upgrade Required** when it arrived
over plain HTTP and the route lists `https` or `h2` (TLS is the fix), otherwise with **400**.

#### gRPC routes: `grpc` and `grpcs`

Flow does not detect gRPC from the traffic. You declare a gRPC route by listing `grpc`, `grpcs`, or both:

| You write | The route accepts |
|---|---|
| `allowed-protocols "grpc"` | gRPC from clients on a **cleartext** HTTP/2 connection (h2c) |
| `allowed-protocols "grpcs"` | gRPC from clients on a **TLS** HTTP/2 connection |
| `allowed-protocols "grpc" "grpcs"` | either |

- A gRPC route implies `POST`, so `allowed-methods` can be left out. If you write it, it must be exactly `"POST"`.
- A gRPC route lists only `grpc` and/or `grpcs`; do not mix them with `http`, `https`, `h1` or `h2`.
- Every connector on a gRPC route must be HTTP/2 only: `proto="grpc"`, `proto="grpcs"` or `proto="h2-only"`.
- The client's transport is enforced. Plain HTTP/1.1 gets **400**; a cleartext client on a `grpcs`-only route gets
  **426**; a TLS client on a `grpc`-only route gets **400**.
- The route says how **clients** reach Flow; the connector's `proto="grpc"` or `proto="grpcs"` says how Flow reaches the
  **backend**. They are independent, so TLS in and cleartext out is `allowed-protocols "grpcs"` with `proto="grpc"`.

To accept TLS + HTTP/2 only, and reject TLS + HTTP/1.1:

```kdl
allowed-protocols "h2"
```

See [Routing](routing.md) for the `match` block and how competing routes are scored.

### Timeouts at a glance

Flow has two hops, and each has its own read and write timeout. They are set in different places and behave differently.

```text
                 downstream hop                          upstream hop
           (set on the route)                     (set on the connector address)

  Client ──────────────────────────►  Flow  ──────────────────────────► Backend
         downstream-read-timeout            write-timeout-secs
         (waiting for the client            (waiting to send to the backend)
          to send)

  Client ◄──────────────────────────  Flow  ◄────────────────────────── Backend
         downstream-write-timeout           read-timeout-secs
         (waiting for the client            (waiting for the backend
          to accept data)                    to send)
```

| Timeout | Hop | Set on | Default | Applies to |
|---|---|---|---|---|
| `downstream-read-timeout` | Client to Flow | the route | 60 s | HTTP/1.1 clients only |
| `downstream-write-timeout` | Flow to client | the route | none | HTTP/1.1 clients only |
| `read-timeout-secs` | Backend to Flow | the connector address | none | HTTP/1.1 and HTTP/2 |
| `write-timeout-secs` | Flow to backend | the connector address | none | HTTP/1.1 and HTTP/2 |

Every one of these is an idle timer: it fires when a single read or write waits longer than the limit, not when a whole call takes too long. For streaming traffic, see [Choosing timeouts by traffic type](#choosing-timeouts-by-traffic-type).

The downstream timeouts are fields of the `route`. The upstream timeouts are attributes on each backend address inside `connectors`, so they can differ per backend:

```kdl
services {
    Api {
        listeners {
            "0.0.0.0:8080"
        }
        routes {
            route {
                name "orders"
                match {
                    path-prefix "/orders"
                }
                allowed-methods "GET" "POST"
                allowed-protocols "http" "h1"
                downstream-read-timeout 60
                downstream-write-timeout 30
                connectors {
                    "10.0.0.5:8080" read-timeout-secs=30 write-timeout-secs=30
                }
            }
        }
    }
}
```

With this route, Flow waits up to 60 seconds for a silent HTTP/1.1 client and drops a client that stalls for 30 seconds on a write. It fails a request with a 502 when the backend is silent for 30 seconds. Details: [downstream](#downstream-timeout-reference) and [upstream](connectors.md#tuning).

### Downstream timeout reference

Both downstream timeout fields are **H1-only** — they have no effect on HTTP/2 downstream connections.

| Field | Default | H1 | H2 | Values |
|---|---|---|---|---|
| `downstream-read-timeout` | 60 s | ✅ | no-op | `"None"` (disable), positive integer (seconds) |
| `downstream-write-timeout` | none | ✅ | no-op | positive integer (seconds) |

### `downstream-read-timeout` (optional)

Controls the downstream H1 read timeout for this route. The default is **60 seconds** — correct for normal REST routes and for SSE responses, but too short for WebSocket, where the connection is read from the client after the upgrade and a silent connection is closed.

| Value | Meaning |
|---|---|
| absent | Default (60 s) |
| `"None"` | Disabled — no read timeout; required for WebSocket |
| positive integer | Explicit cap in seconds (e.g. `3600`) |

```kdl
downstream-read-timeout "None"   // WebSocket — unbounded
downstream-read-timeout 3600     // generous-but-bounded (1 hour)
```

`0` is rejected. No-op on HTTP/2 downstream connections. See [Streaming and WebSocket](../data-plane/streaming-and-websocket.md)
for full SSE and WebSocket configuration examples.

### `downstream-write-timeout` (optional)

Controls the downstream H1 write timeout for this route. There is **no write timeout by default** — a stalled client can hold the connection open indefinitely. Set a positive integer to cap how long Flow waits for the client to accept a write.

| Value | Meaning |
|---|---|
| absent | No write timeout (the default) |
| positive integer | Explicit cap in seconds (e.g. `30`) |

```kdl
downstream-write-timeout 30    // drop clients that stall for > 30 s on a write
```

`0` is rejected. No-op on HTTP/2 downstream connections. See [Streaming and WebSocket](../data-plane/streaming-and-websocket.md)
for streaming protocol configuration examples.

### Choosing timeouts by traffic type

Timeouts guard against stuck connections, but a timeout that is right for a request and response is wrong for a stream that is quiet between messages. Match the settings to the traffic on the route.

| Traffic | `downstream-read-timeout` (HTTP/1.1 clients) | Upstream `read-timeout-secs` and `write-timeout-secs` | `h2-ping-interval-secs` | HTTP/2 |
|---|---|---|---|---|
| REST (request and response) | Default (60 s) | Optional, for example 30 | Not needed | Optional |
| SSE | Default; no setting needed | Never set | 30 on an HTTP/2 upstream | Optional |
| WebSocket | `"None"` | Never set | Not applicable (HTTP/1.1 only) | Not supported |
| gRPC, unary calls | Not applicable (HTTP/2 clients) | Optional, for example 10 | Optional | `offer-h2=true` on the listener; `allowed-protocols "grpc"` or `"grpcs"` on the route; `proto="grpc"` (cleartext) or `proto="grpcs"` with `tls-sni` (TLS) on the connector |
| gRPC, streaming calls | Not applicable | Never set | 30 | Same as unary |

Two more settings apply to client connections. `downstream-write-timeout` reclaims connections from HTTP/1.1 clients that stop reading, and is off by default. `max-h2-streams` needs no setting, because it defaults to 100.

**Why the upstream timeouts differ.** `read-timeout-secs` and `write-timeout-secs` fire when a single read or write waits longer than the limit, so they are idle timers, not limits on how long a call may last. They suit a request and response, where silence means a hung backend, and they cut a stream that is merely quiet. For a stream, use `h2-ping-interval-secs` on HTTP/2 upstreams: Flow probes the connection and closes it only if the peer stops answering. Flow has no limit on the total duration of an HTTP/2 stream; the client's own deadline bounds it.

**REST.** A backend that does not answer within 30 seconds fails the request with a 502.

```kdl
services {
    Api {
        listeners {
            "0.0.0.0:8080"
        }
        routes {
            route {
                name "orders"
                match {
                    path-prefix "/orders"
                }
                allowed-methods "GET" "POST"
                allowed-protocols "http" "h1"
                connectors {
                    "10.0.0.5:8080" read-timeout-secs=30 write-timeout-secs=30
                }
            }
        }
    }
}
```

**SSE.** No upstream timeouts, and an optional write timeout to drop clients that stop reading. With an HTTP/2 upstream, add a ping interval:

```kdl
services {
    Events {
        listeners {
            "0.0.0.0:8080"
        }
        routes {
            route {
                name "events"
                match {
                    path-prefix "/events"
                }
                downstream-write-timeout 30
                allowed-methods "GET"
                allowed-protocols "http" "h1"
                connectors {
                    "10.0.0.6:8080" proto="h2-only" allow-h2c=true h2-ping-interval-secs=30
                }
            }
        }
    }
}
```

For an HTTP/1.1 upstream, drop `proto`, `allow-h2c`, and the ping interval; there is nothing to tune upstream.

**WebSocket.** A WebSocket is read from the client after the upgrade, and the default 60-second read timeout closes a silent connection, so disable it. The upstream connector sets no timeouts.

```kdl
services {
    Realtime {
        listeners {
            "0.0.0.0:8080"
        }
        routes {
            route {
                name "ws"
                match {
                    path-prefix "/ws"
                }
                downstream-read-timeout "None"
                allowed-methods "GET"
                allowed-protocols "http" "h1"
                connectors {
                    "10.0.0.7:8080"
                }
            }
        }
    }
}
```

**gRPC.** The listener accepts cleartext HTTP/2, and the connector speaks HTTP/2 to the backend. Timeouts belong to the connector, so give each call type its own route: the unary method has a read timeout, and the streaming method has a ping interval and no read timeout. Both routes can point to the same backend and share one connection, and each keeps its own settings.

```kdl
services {
    Grpc {
        listeners {
            "0.0.0.0:8080" offer-h2=true
        }
        routes {
            route {
                name "orders-get"
                match {
                    path-prefix "/shop.Orders/GetOrder"
                }
                allowed-protocols "grpc"
                connectors {
                    "10.0.0.8:50051" proto="grpc" read-timeout-secs=10 write-timeout-secs=10
                }
            }
            route {
                name "orders-watch"
                match {
                    path-prefix "/shop.Orders/WatchOrders"
                }
                allowed-protocols "grpc"
                connectors {
                    "10.0.0.8:50051" proto="grpc" h2-ping-interval-secs=30
                }
            }
        }
    }
}
```

For TLS from gRPC clients, give the listener a certificate and key (`cert-path`, `key-path`), keep `offer-h2=true`, and use `allowed-protocols "grpcs"`. For TLS to the backend, use `proto="grpcs"` with `tls-sni` on the connector. See [gRPC](../data-plane/grpc.md) for the SSE, WebSocket, and gRPC details.
