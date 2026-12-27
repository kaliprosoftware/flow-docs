# Configuration Reference

> **New here?** Start with [Getting Started](../getting-started/README.md) or [Technical Overview](../getting-started/technical-overview.md)
> **Making a decision?** See [Choose your setup](../data-plane/choose-your-setup.md)
> **Know what to expect?** See [How Flow Behaves](../operations/behavior.md)
> **Looking for something specific?** [TLS and HTTP/2](../data-plane/tls-and-http2.md) • [Routing](routing.md) • [Policies](../policies/README.md) • [Performance](../performance/README.md)

Flow is configured with a single [KDL](https://kdl.dev) file, passed with `--config-kdl`.
The file has two top-level blocks: `system` and `services`.

<!-- check-docs: skip -->
```kdl
system {
    // process-wide settings
}

services {
    MyService {
        // listeners, routes, connectors
    }
}
```

For complete files to start from, see [Examples](../getting-started/examples.md).

## Validating

Always check a config before deploying it:

```bash
flow --config-kdl myconfig.kdl --validate-configs
```

Flow parses the file, builds every route and connector, and exits — without binding ports.
Errors point at the exact line.

---

## How many times can each item appear?

Most settings and blocks may appear **once** in their scope; a few are **lists** that
repeat. Setting a "once" item twice is a config error — Flow rejects it at load and points at
the second occurrence.

| Scope | Appears **once** | Can **repeat** |
|---|---|---|
| Top level | `system`, `services` | — |
| `system` | `threads-per-service`, `shutdown-timeout-secs`, `daemonize`, `pid-file`, `upgrade-socket`, `ca-file`, `real-ip-source`, `trusted-proxies`, `logging`, `metrics`, `control-plane`, `dns-resolver` | — |
| `system.trusted-proxies` | — | `cidr` |
| `system.logging` | `app-log` | `file-log-destination` |
| `system.logging.app-log` | `level`, `output`, `log-dir` | — |
| `system.logging.access-log` | *(reserved — content ignored)* | — |
| `system.logging.file-log-destination` | `name`, `output`, `path`, `queue-capacity`, `overflow-policy`, `evict-high-watermark`, `evict-low-watermark`, `buffer-bytes`, `flush-interval-ms`, `inactive-timeout-ms`, `max-retries`, `retry-delay-ms`, `write-timeout-ms`, `io-pool-size`, `overflow-cooldown-ms`, `high-watermark`, `capacity-warning-threshold` — each once; see [file-log](../policies/file-log.md) | — |
| A service or route's `logging` block | — | `filter` nodes (`kind="file-log"`) |
| `system.metrics` | `listen`, `enabled`, `tls`, `auth`, `allow`, `insecure-allow-public`, `groups` | — |
| `system.metrics.groups` | `dns`, `bandwidth` | — |
| `system.dns-resolver` | `ndots`, `timeout-secs`, `attempts`, `ip-version`, `empty-answer-threshold` | `nameserver`, `search-domain` |
| `services` | — | named service blocks (service names must be unique) |
| A service | `listeners`, `routes`, `path-control`, `cors`, `logging`, `forwarded`, `route-cache-dynamic-capacity`, `keepalive-timeout-secs` | — |
| `listeners` | — | listener address lines |
| `routes` | — | `route` blocks (route names must be unique within the service) |
| A route | `name`, `match`, `connectors`, `allowed-methods`, `allowed-protocols`, `path-control`, `cache-response`, `cors`, `logging`, `downstream-read-timeout`, `downstream-write-timeout` | — |
| `cors` | `allow-origins`, `allow-methods`, `allow-headers`, `expose-headers`, `expose-flow-headers`, `allow-credentials`, `max-age-secs`, `preflight-status`, `allow-private-network`, `enabled` (route level only) — each once; see [CORS](../policies/cors.md) | — |
| `match` | — | matchers, which must all match, and those inside `all` / `any` |
| `connectors` | `load-balance` | backend address lines |
| A connector | each attribute (`proto`, `tls-sni`, `max-h2-streams`, `disabled`, timeouts…) — each once | — |
| `load-balance` | `selection` (with required `key` attribute for `"FNV"`/`"Ketama"`), `discovery`, `health-check`, `health-check-path`, `health-check-interval-secs`, `health-check-timeout-secs`, `unhealthy-threshold`, `healthy-threshold`, `circuit-breaker { … }` | — |
| `circuit-breaker` | `error-threshold-pct`, `window-secs`, `min-requests`, `cooldown-secs`, `probe-requests`, `window-strategy`, `bucket-count` (only with `window-strategy "TimeBuckets"`) | — |
| `path-control` | `request-filters`, `upstream-request`, `upstream-response` | — |
| A filter phase | — | `filter` nodes |

Two things that look like exceptions but aren't:

- **`allowed-methods` / `allowed-protocols` appear once but take many values** —
  `allowed-methods "GET" "POST"`, one line with several arguments. Two separate
  `allowed-methods` lines is an error.
- **A route has one `match` block, for any number of conditions.** Matchers listed in it must all
  match. To accept one of several, put them in `any`. See [Routing](routing.md#implicit-and--multiple-matchers-in-one-match-block).

---

## The reference, by block

A Flow config has two top-level blocks — `system` and `services` — and each piece has its own page:

| Page | Covers |
|---|---|
| [`system`](system.md) | Process-wide settings: logging, real client IP, forwarded headers, metrics |
| [Services](services.md) | The service container and service-level settings |
| [Listeners](listeners.md) | Listener addresses, binding, and offering HTTP/2 |
| [Routes](routes.md) | Route fields: `name`, allowed methods and protocols, timeouts |
| [Connectors](connectors.md) | Upstreams: load balancing, discovery, health checks, circuit breaking, protocol/TLS, tuning |
| [Routing](routing.md) | The `match` block, matchers, and how competing routes are scored |
| [DNS](dns.md) | DNS discovery and resolver configuration |
| [Command line](cli.md) | CLI flags and how they interact with the file |

---

## Path control (policies)

Filters that inspect or rewrite requests and responses. They can be attached at the
**service** level (applies to every route) or the **route** level.

```kdl
path-control {
    request-filters {
        filter kind="ip-restriction" deny="10.0.0.0/8"
    }
    upstream-request {
        filter kind="header-transform" {
            upsert {
                header name="x-api-key" value="secret"
            }
        }
    }
    upstream-response {
        filter kind="timing-header"
    }
}
```

See [Policies](../policies/README.md) for every available filter and its options.

---

## Command line

A few settings can also be given on the command line. The interaction is **not** a simple
"CLI wins" rule — switches like `--daemonize` can only be turned *on* from the CLI, and
`--pidfile` / `--upgrade-socket` must *agree* with the config file or Flow refuses to start.
`--license-file` (and its `FLOW_LICENSE_FILE` env-var equivalent) has no config-file form at
all. The license is checked after the file is read.

See the [Command-line reference](cli.md) and [Licensing](../operations/license.md) for the details.
