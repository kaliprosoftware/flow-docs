> **Configuration:** [Index](README.md) • [system](system.md) • [Services](services.md) • [Listeners](listeners.md) • [Routes](routes.md) • [Connectors](connectors.md) • [Routing](routing.md) • [DNS](dns.md) • [CLI](cli.md)

# Connectors (upstreams)

Connectors are the backends a route forwards to. The node name is the upstream socket
address; everything else is an attribute.

```kdl
connectors {
    load-balance {
        selection "RoundRobin"
        discovery "Static"
    }

    "10.0.0.1:3000" tls-sni="backend.internal" proto="h2-or-h1"
    "10.0.0.2:3000" tls-sni="backend.internal" proto="h2-or-h1"
}
```

### Multiple backends

List as many backend addresses as needed — Flow distributes traffic across all of them according to the `selection` strategy:

```kdl
connectors {
    load-balance {
        selection "RoundRobin"
        health-check "Active"
    }
    "10.0.0.1:3000"
    "10.0.0.2:3000"
    "10.0.0.3:3000"
}
```

With DNS discovery, a single hostname that resolves to multiple IPs works the same way — Flow maintains the pool automatically as the address changes (see [DNS as a load balancer](dns.md#multiple-addresses-dns-as-a-load-balancer)):

```kdl
connectors {
    load-balance {
        selection "RoundRobin"
        discovery "Dns"
        health-check "Active"
    }
    "orders-svc.default.svc.cluster.local:8080"
}
```

### Load balancing

| `selection` | Order / behavior |
|---|---|
| `"RoundRobin"` | Cycles through backends in the order they are listed in the config — request 1 → first backend, request 2 → second, and so on, wrapping around. Default. |
| `"Random"` | Picks a backend at random for each request. No guaranteed order. |
| `"FNV"` | FNV hash of the selector key — the same key always maps to the same backend. Sticky, but remaps all keys when the pool size changes. |
| `"Ketama"` | Consistent hash of the selector key — sticky and stable under membership change. When a backend is added or removed, only a fraction of keys remap. Preferred over `"FNV"` when backends join or leave frequently. |

**When to use which:**
- Homogeneous backends with no session state → `RoundRobin`
- Simple even spread without ordering guarantees → `Random`
- Session affinity (e.g. cache locality, or sticky sessions on backends that keep state in memory) → `Ketama`
- Session affinity on a stable, rarely-changing pool → `FNV`

`"FNV"` and `"Ketama"` require a `key` attribute — Flow rejects the config without one. `key` controls what is hashed:

```kdl
selection "Ketama" key="UriPath"
```

| `key` | Hashed on |
|---|---|
| `UriPath` | Request URI path |
| `SourceAddrAndUriPath` | Client IP + URI path. Uses the resolved client IP — set `real-ip-source` for consistent hashing behind a proxy. |

### Discovery

`discovery` controls how Flow builds and maintains the upstream backend pool.

| `discovery` | Behavior |
|---|---|
| `"Static"` | Fixed set of backends for the life of the process. IP addresses are used as-is. Hostname connectors are resolved **once at startup** via the OS resolver and only the **first A record** is kept — subsequent records and any future DNS changes are ignored until restart. No background work. |
| `"Dns"` | Periodic DNS re-resolution. Flow resolves the connector hostname on startup and re-resolves it at the interval set by `dns-interval-secs` (default `30`). The backend pool is updated automatically when the address changes — no restart needed. |

**When is each used?**

Flow auto-detects the right mode from the connector address:
- An IP address (e.g. `"10.0.0.1:3000"`) → `Static`
- A hostname (e.g. `"backend.internal:443"`) → `Dns`

You can override the auto-detection by writing `discovery` explicitly in the `load-balance` block. The most common reason to do this is `discovery "Static"` with a hostname when you want a single stable connection target resolved once at startup (e.g. a well-known external host like `httpbin.org` whose IP rarely changes). Only the first A record is used — if you need resiliency across multiple IPs or automatic failover when an address changes, use `discovery "Dns"` instead.

```kdl
connectors {
    load-balance {
        selection "RoundRobin"
        discovery "Static"      // force static even though the address is a hostname
    }
    "httpbin.org:443" tls-sni="httpbin.org" proto="h2-or-h1"
}
```

For DNS discovery, use a hostname connector. `discovery "Dns"` is auto-detected from the hostname — only set it explicitly when you also want to tune `dns-interval-secs`:

```kdl
// Plaintext HTTP — common for internal Kubernetes services
connectors {
    load-balance {
        selection "RoundRobin"
    }
    "orders-svc.default.svc.cluster.local:8080"
}

// TLS — external service or when the backend requires TLS
connectors {
    load-balance {
        selection "RoundRobin"
        discovery "Dns"         // explicit because we're setting dns-interval-secs
    }
    "catalog.internal:443" proto="h2-or-h1" dns-interval-secs=30
    // tls-sni defaults to the hostname ("catalog.internal") — only set it
    // explicitly when you need a different SNI value.
}
```

**System DNS resolver** — see [DNS Resolution](dns.md) for the full picture. Flow uses `/etc/resolv.conf` by default (correct for Kubernetes, Docker, and bare-metal). To override, add a `dns-resolver` block to `system`:

```kdl
system {
    dns-resolver {
        nameserver "10.96.0.10:53"        // Kubernetes CoreDNS
        nameserver "8.8.8.8:53"           // fallback
        search-domain "svc.cluster.local"
        search-domain "cluster.local"
        ndots 5
        timeout-secs 5
        attempts 2
        ip-version "dual"
        empty-answer-threshold 3
    }
}
```

| Setting | Repeats | Default | Meaning |
|---|---|---|---|
| `nameserver` | yes | *(system)* | DNS server to query, as `IP:port`. Replaces the system resolver entirely when set. Provide at least two for redundancy. |
| `search-domain` | yes | *(system)* | Search domain appended when a bare hostname does not resolve. Equivalent to `search` in `/etc/resolv.conf`. |
| `ndots` | no | *(`resolv.conf`, else 1)* | Dots in a name below which search domains are tried first before a global lookup. Mirrors the `ndots` option in `/etc/resolv.conf`. Kubernetes clusters conventionally use `5`. |
| `timeout-secs` | no | *(`resolv.conf`, else 5)* | Per-query timeout in seconds before the resolver retries or fails. |
| `attempts` | no | *(`resolv.conf`, else 2)* | Number of retry attempts per DNS query before returning a failure. |
| `ip-version` | no | `"dual"` | `"ipv4"` (A records only), `"ipv6"` (AAAA only), or `"dual"` (both). Use `"ipv4"` when backends publish AAAA records Flow cannot reach. Global to all hostname connectors; a name with no records of the selected family counts as an empty answer. See [DNS Resolution](dns.md#which-record-types-are-used). |
| `empty-answer-threshold` | no | `3` | Consecutive NXDOMAIN / empty answers before the backend pool is cleared. Integer ≥ 1. |

`search-domain`, `ndots`, `timeout-secs`, and `attempts` apply with or without `nameserver`. Without `nameserver`, Flow starts from `/etc/resolv.conf` and overrides only the settings you specify. A `search-domain` list replaces the `search` list from `resolv.conf`.

The connector-level `dns-interval-secs` attribute controls how often Flow re-resolves that specific hostname (default `30` seconds). Set it on the connector line, not in `dns-resolver`:

```kdl
"catalog.internal:443" proto="h2-or-h1" dns-interval-secs=30
```

| Connector attribute | Default | Meaning |
|---|---|---|
| `dns-interval-secs` | `30` | Seconds between DNS re-resolution attempts for this hostname. Only applies to `discovery "Dns"` connectors; ignored on IP-address connectors. Lower values pick up DNS changes faster at the cost of more resolver queries. |

**Startup behavior**: Flow resolves every DNS connector hostname at startup before opening any listener. If a hostname fails to resolve at startup, Flow starts with an empty backend pool for that connector and logs an error — every request to a route backed by that connector receives `502` until the next re-resolution succeeds, so the empty pool is a fault, not a warning. Flow does not refuse to start on a DNS failure; a transient resolver blip does not prevent the process from coming up.

**Re-resolution**: background re-resolution runs on the `dns-interval-secs` timer. If a re-resolution fails with a transient error (timeout, SERVFAIL), the existing pool is kept — the last known-good addresses continue serving traffic. If the name returns no addresses (NXDOMAIN or an empty answer), the pool is kept until `empty-answer-threshold` (default 3) consecutive occurrences, then cleared, after which routes return `502`. Each kept-stale failure is logged at `warn`; clearing the pool is logged at `error`, because the route can then no longer serve. A successful re-resolution replaces the pool atomically. See [DNS Resolution](dns.md#when-dns-fails).

**Hostname format**: use `host:port`, not a bare hostname. Flow does not infer a default port from the scheme.

### Health checking

`health-check` in the `load-balance` block controls backend probing. `"None"` (the default) sends no probes; `"Active"` sends a periodic HTTP GET to each backend. Health checking works with static and DNS-discovered connectors.

```kdl
connectors {
    load-balance {
        selection "RoundRobin"
        health-check "Active"
        health-check-path "/healthz"       // default
        health-check-interval-secs 10      // default
        health-check-timeout-secs 2        // default
        unhealthy-threshold 3              // default
        healthy-threshold 2                // default
    }
    "10.0.0.1:3000"
    "10.0.0.2:3000"
}
```

All fields except `health-check "Active"` are optional. For what each field does, how probing works, and when to combine it with circuit breaking, see [Health checking](../policies/health-checking.md).

### Circuit breaking

`circuit-breaker` is a block inside `load-balance` that trips a backend when its error rate on real traffic exceeds a threshold.

```kdl
connectors {
    load-balance {
        selection "RoundRobin"
        circuit-breaker {
            error-threshold-pct 50           // default
            window-secs 60                   // default
            min-requests 5                   // default
            cooldown-secs 30                 // default
            probe-requests 1                 // default
            window-strategy "SlidingWindow"  // default; or "TimeBuckets"
        }
    }
    "10.0.0.1:3000"
    "10.0.0.2:3000"
}
```

All fields are optional. `bucket-count` (default `10`, at least `2`) is valid only with `window-strategy "TimeBuckets"`. For what each field does, the state machine, the window strategies, and tuning, see [Circuit breaker](../policies/circuit-breaker.md).

### Disabled connectors

`disabled=true` marks a connector Flow never uses: it is not resolved, not health checked, not part of the circuit breaker, and never chosen. It is for a route that answers every request itself, such as a [permanent redirect](../policies/redirect.md) or a maintenance response, where the connector exists only because every route needs a `connectors` block.

```kdl
connectors {
    "127.0.0.1:1" disabled=true
}
```

The address and attributes are still checked for syntax, so a typo fails when the configuration loads. If every connector of a route is disabled and a request reaches the backend step (the route has no policy that answers it), the client gets a `502`. A temporary redirect keeps its real connectors and does not disable them.

### Protocol and TLS

| Attribute | Meaning |
|---|---|
| `proto` | `h1-only`, `h2-only`, `h2-or-h1`, `grpc`, or `grpcs`. Omitted means HTTP/1.1. `grpc` and `grpcs` declare a gRPC backend: see below. See the strictness note below. |
| `tls-sni` | Enables TLS to the upstream, with this SNI/hostname. **Required for HTTP/2 over TLS.** |
| `allow-h2c` | Opt in to **cleartext HTTP/2**. Requires `proto="h2-only"` and **no** `tls-sni`. `proto="grpc"` implies it. |
| `verify-cert` | Verify the upstream's certificate chain. Default `true`. |
| `verify-hostname` | Verify the hostname against the cert. Default `true`. Useful to disable when the cert has an IP SAN. |
| `ca-cert-path` | PEM file used as the *exclusive* CA trust store for this connector only. |

**How TLS and HTTP/2 interact:**

| You want | Set |
|---|---|
| HTTP/1.1, cleartext | *(nothing — the default)* |
| HTTP/1.1 over TLS | `tls-sni="host"` `proto="h1-only"` |
| HTTP/2 over TLS | `tls-sni="host"` `proto="h2-only"` (or `h2-or-h1` to allow fallback) |
| **HTTP/2 cleartext (h2c)** | `proto="h2-only"` `allow-h2c=true` |

`allow-h2c` is mutually exclusive with `tls-sni` and rejects `h2-or-h1` — cleartext has no
ALPN, so there is no negotiation and no HTTP/1.1 fallback. The backend **must** accept
prior-knowledge h2c or the connection fails.

> #### Declaring a gRPC backend: `proto="grpc"` and `proto="grpcs"`
>
> Flow does not detect gRPC from the traffic. You declare it on the connector, and you choose the transport:
>
> | You write | It means | Same as |
> |---|---|---|
> | `proto="grpc"` | gRPC over cleartext HTTP/2 | `proto="h2-only" allow-h2c=true` |
> | `proto="grpcs"` and `tls-sni="<name>"` | gRPC over TLS | `proto="h2-only" tls-sni="<name>"` |
>
> Both are strict, like `h2-only`: a backend that does not speak HTTP/2 fails with a 502. `proto="grpc"` cannot be combined with
> `tls-sni`, and `proto="grpcs"` cannot be combined with `allow-h2c`. The longer spellings stay valid.
>
> `proto="grpcs"` needs an SNI name — the name checked against the backend's certificate. A connector written as a
> hostname uses that hostname, so `tls-sni` is optional there; a connector written as an IP address has no name to use
> and is refused without it.

> #### `h2-only` is strict — it will not silently fall back to HTTP/1.1
>
> When you set `proto="h2-only"`, Flow **requires** the backend connection to be HTTP/2.
> If the backend does not negotiate HTTP/2 over TLS (it only speaks HTTP/1.1, is
> misconfigured, or an intermediary strips the `h2` ALPN), Flow returns **502** for that
> request rather than quietly proxying it over HTTP/1.1. This surfaces the mismatch instead
> of hiding it — a connector labelled `h2-only` that is actually talking HTTP/1.1 is almost
> always a configuration error you want to know about.
>
> If HTTP/1.1 is an acceptable outcome for that backend, use **`proto="h2-or-h1"`** instead:
> it advertises both protocols and cleanly uses whichever the backend supports (and upgrades
> to HTTP/2 automatically if the backend gains support later — no config change). Cleartext
> **h2c** is inherently strict the same way: a backend that does not speak prior-knowledge
> h2c fails to connect rather than falling back.

Use h2c to drop upstream TLS crypto while keeping HTTP/2 multiplexing. It is the fastest
configuration Flow offers, but the hop is unencrypted — only use it on trusted internal
networks. See [Performance](../performance/README.md).

> ⚠️ **`verify-cert=false` disables all certificate validation** for that connector,
> including against forged certificates. Development and testing only.

### Tuning

| Attribute | Default | H1 | H2 | Meaning |
|---|---|---|---|---|
| `max-h2-streams` | **100** | — | ✅ | Concurrent HTTP/2 streams per upstream connection. |
| `idle-timeout-secs` | none | ✅ | ✅ | How long an idle upstream connection is kept in the pool. |
| `read-timeout-secs` | none | ✅ | ✅ | Max wait per read from the upstream. **Never set on streaming backends** (SSE, streaming gRPC methods, WebSocket) — fires on idle intervals, not total duration. |
| `write-timeout-secs` | none | ✅ | ✅ | Max wait per write to the upstream. **Never set on streaming backends** for the same reason. |
| `h2-ping-interval-secs` | none | — | ✅ | HTTP/2 keepalive PING interval. Use instead of `read-timeout-secs` on long-lived HTTP/2 connections. |

`read-timeout-secs` and `write-timeout-secs` default to no timeout (unlimited wait). They apply to **both H1 and H2** upstream connections — unlike the downstream timeouts below, which are H1-only.

**`max-h2-streams`** is the one worth understanding. It controls how many requests Flow can
have in flight over a *single* upstream connection. Multiplexing is the main reason to use
HTTP/2 upstream at all: without it, every concurrent request needs its own connection — and
its own TLS handshake — which caps your throughput.

Flow defaults it to **100** on any connector that can negotiate HTTP/2 (`h2-only`,
`h2-or-h1`, or h2c). You do not need to set it. Raise or lower it only if you know your
backend's limit:

- The effective limit is the **smaller** of your value and the backend's advertised
  `SETTINGS_MAX_CONCURRENT_STREAMS`. Setting 1000 against a backend that allows 100 gets you
  100.
- If the backend advertises no limit, your value is the only cap.
- It is ignored on `h1-only` connectors — HTTP/1.1 has no multiplexing. Flow warns at startup
  if you set it there.

Integer attributes reject negative, non-integer, and overflowing values. `0` is rejected
wherever it has no sensible meaning — `max-h2-streams=0` is an error rather than a silent way
to disable HTTP/2 (use `proto="h1-only"` for that).

**Unknown attributes are rejected at load.** A typo'd or misplaced attribute (for example
`max-h2-streams` on a listener line instead of a connector) is a hard error naming the
offending key — not silently ignored. If a setting seems to have no effect, `--validate-configs`
will tell you whether the parser accepted it.
