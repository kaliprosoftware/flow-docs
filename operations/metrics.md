# Metrics

> **Metrics:** [Setup](metrics.md) • [Security](metrics-security.md) • [Metric list](metrics-reference.md) • [Queries](metrics-queries.md)

Flow can expose Prometheus metrics on a separate endpoint: request counts, total and Flow-overhead latency, in-flight requests, long-lived streams (SSE and WebSocket), and optional families for latency per stage, DNS and bandwidth. This page covers how to turn it on and scrape it.

| I want to | Read |
|---|---|
| Protect the endpoint with TLS, a password or token, or an address list | [Metrics security](metrics-security.md) |
| Look up a metric or a label, or estimate the number of series | [Metric list](metrics-reference.md) |
| Find out what is slow or failing, with ready-made queries | [Metrics queries](metrics-queries.md) |
| Start from a complete configuration | [`examples/metrics-enabled.kdl`](../examples/metrics-enabled.kdl) |

## Turning it on

Metrics are **off** unless `system` has a `metrics` block with a `listen` address:

```kdl
system {
    metrics {
        listen "127.0.0.1:9090"
        // enabled true                 // default; false keeps the block but turns everything off
        // tls cert-path="…" key-path="…"  // optional — see Security
        // groups {                     // optional families, all off by default
        //     dns true
        //     bandwidth true
        //     latency-breakdown true
        // }
    }
}
```

| Setting | Default | Meaning |
|---|---|---|
| `listen` | *(required)* | `IP:port` the metrics endpoint binds to. No hostnames, port `0` is rejected. Must not be the same address as any service listener. |
| `enabled` | `true` | `false` keeps the block in the file (it is still validated) but Flow starts no metrics listener, registers no metrics, and records nothing. Useful for switching metrics off per environment without deleting the block. |
| `tls` | — | `cert-path="…" key-path="…"` serves the endpoint over TLS instead of plain HTTP. Both or neither — see [Securing the endpoint](metrics-security.md#securing-the-endpoint). |
| `auth` | — | `basic` or `bearer` — require a credential on every scrape. See [Securing the endpoint](metrics-security.md#securing-the-endpoint). |
| `allow` | unrestricted | `cidr "…"`, repeatable — restrict scrapes to these source ranges. See [Securing the endpoint](metrics-security.md#securing-the-endpoint). |
| `insecure-allow-public` | `false` | Explicit opt-out of the refusal below. See [Securing the endpoint](metrics-security.md#securing-the-endpoint). |
| `groups` | all off | Optional metric families. Each group is a boolean: `dns`, `bandwidth`, `latency-breakdown`. Unknown group names are rejected. See [Optional groups](metrics-reference.md#optional-groups). |

### Rules

- **The `metrics` block's own shape is file-only** — there is no command-line flag or environment variable for `listen`, `enabled`, `tls`, or which `groups` are on; the block lives under `system`, appears once, and each key inside it appears once. `auth`'s *credential value* is the one deliberate exception — see [Securing the endpoint](metrics-security.md#securing-the-endpoint) for why.
- **One endpoint for the whole process.** Metrics for every service and route are served from the one `listen` address and told apart by the `service` and `route` labels. When metrics are enabled, every route is recorded; there is no per-route or per-service switch.
- **`listen` must be an IP address and port,** IPv4 or IPv6 (`"127.0.0.1:9090"`, `"[::1]:9090"`, `"0.0.0.0:9090"`). Hostnames, Unix sockets and port `0` are rejected.
- **`listen` must not clash with any service listener.** The same rule as for service listeners applies: two TCP addresses clash when they have the same port and the same IP, or when either one is a wildcard (`0.0.0.0` or `::`) on that port. So `127.0.0.1:9090` and `10.0.0.1:9090` can coexist, but `0.0.0.0:9090` clashes with a service listening on `127.0.0.1:9090`. The check also applies when `enabled` is `false`.
- **`tls` needs both `cert-path` and `key-path`, or neither.** Same files a service listener's own TLS would use (PEM cert, PEM private key); an unreadable or unparsable file is a startup failure, not a silent fallback to plain HTTP.
- **`auth` takes exactly one scheme block, `basic` or `bearer`.** Neither, or both, is rejected. See [Securing the endpoint](metrics-security.md#securing-the-endpoint) for each scheme's attributes and how its credential is resolved.
- **`allow` takes any number of `cidr "…"` entries,** each a valid IPv4 or IPv6 CIDR range; an empty `allow { }` block is accepted and means the same as omitting `allow` entirely — unrestricted. Anything other than `cidr` inside it, or an invalid range, is rejected.
- **A non-loopback `listen` with `tls`, `auth`, and `allow` all absent is refused when the config loads** — that combination would expose route names, traffic volumes, and backend hostnames to anyone who can reach the port, with nothing in front of it at all. Set `insecure-allow-public true` to start anyway; Flow then logs a loud warning on every start reminding you that it did. One of the three present (even just one) downgrades this to the ordinary non-loopback warning below, not a refusal — `insecure-allow-public` only matters for "all three missing." **Only applies when `enabled` isn't `false`** — a disabled block starts no listener at all, so there's nothing to expose and nothing to refuse; a template config kept inert on purpose is validated, not rejected.
- **`groups` takes only the names `dns`, `bandwidth` and `latency-breakdown`,** each set to `true` or `false`. An empty `groups { }` block is allowed and turns nothing on. An unknown group, a non-boolean value, or the same group or block twice is rejected.
- **Nothing is started or recorded when disabled.** With `enabled false` (or no block at all), Flow opens no extra listener and the request path records nothing.
- **The metrics listener uses its own thread,** separate from the `threads-per-service` workers.

Errors are reported when the config loads and name the offending line, for example:

```
metrics listen must be IP:port (for example "127.0.0.1:9090"), got 'localhost:9090'
metrics listen address 127.0.0.1:9090 conflicts with listener 127.0.0.1:9090 of service "api"; choose a different address or port
metrics tls: 'cert-path' and 'key-path' must either BOTH be present, or NEITHER
metrics auth: requires exactly one of 'basic' or 'bearer', got none or several
'token-env' and 'token-file' are mutually exclusive — set at most one
metrics allow: unknown entry 'host' — only 'cidr' is accepted
metrics allow > cidr: 'not-a-cidr' is not a valid CIDR range
metrics: listen address 0.0.0.0:9090 is not loopback and has none of tls, auth, or allow configured — this would expose Flow's operational data (route names, traffic volumes, backend hostnames) to any address that can reach this port. Add tls, auth, or allow, or set insecure-allow-public true to start anyway (not recommended).
Unknown metrics group: 'cache' (supported: `dns`, `bandwidth`, `latency-breakdown`)
Unknown metrics setting: 'path' (supported: `listen`, `enabled`, `groups`, `tls`, `auth`, `allow`, `insecure-allow-public`)
```

Settings are read once at startup. Changing them requires a restart.

Flow checks at startup that the metrics address (and every service listener) can be bound, and refuses to start with one list of problems if any cannot. `--validate-configs` checks the shape of the `metrics` block without binding anything — but `tls`'s cert/key files and `auth`'s credential (`-env`/`-file`, or the fallback path-env var) are actually resolved, not just shape-checked, the same way a listener's own `cert-path` is actually read: a missing file or an unset environment variable fails `--validate-configs` too, same posture as a bad certificate path. Run it on the host (or with the same environment) the config will actually run under, not a bare syntax check elsewhere. Add `--validate-configs-with-network` to also check that the addresses can be bound.

> **Planned:** metrics switches for individual policies. See [Roadmap](../roadmap.md#observability).

## Scraping

```yaml
# prometheus.yml
scrape_configs:
  - job_name: flow
    static_configs:
      - targets: ["flow-host:9090"]
```

`/metrics` is Prometheus's default path, so no `metrics_path` is needed.

With `tls` configured, set `scheme: https`; `insecure_skip_verify` is only for a self-signed
cert trusted out of band, never for production:

```yaml
scrape_configs:
  - job_name: flow
    scheme: https
    tls_config:
      insecure_skip_verify: true   # or ca_file: /path/to/ca.pem for a real chain
    static_configs:
      - targets: ["flow-host:9090"]
```

With `auth { basic … }` or `auth { bearer … }` configured, Prometheus's own native scrape-config
support covers both — no custom header needed:

```yaml
scrape_configs:
  - job_name: flow
    basic_auth:
      username: admin
      password: hunter2          # or password_file: /path/to/password
    static_configs:
      - targets: ["flow-host:9090"]

  - job_name: flow
    bearer_token_file: /path/to/token   # or bearer_token: "…" inline
    static_configs:
      - targets: ["flow-host:9090"]
```

### What the endpoint answers

The listener serves `GET /metrics` only. Any other path returns `404` and any other method on `/metrics` returns `405` with `Allow: GET`. Responses are gzip-compressed when the scraper sends `Accept-Encoding: gzip`, which Prometheus does by default. The endpoint runs on its own listener and thread, so scrapes never compete with proxy traffic for worker threads.

## Securing the endpoint

The endpoint speaks plain HTTP, and anyone who can reach it can read it, unless you set `tls`, `auth` or `allow`. Keep it on loopback or an internal interface, and see [Metrics security](metrics-security.md) for the three settings.

## During a zero-downtime upgrade

The metrics endpoint takes part in a [zero-downtime upgrade](upgrades.md) like any other listener; there is nothing to configure.

- **Same address:** if the new configuration keeps the same `listen` address, the new process takes over the metrics socket together with the proxy listeners, so the port keeps answering and there is no gap in your scrapes. The new process's startup bind check is skipped for the same reason.
- **Changed or removed:** if the new configuration changes `listen`, or removes the `metrics` block (or sets `enabled false`), the old socket is closed in the new process and the new address, if any, is bound normally.
- **Counters restart from zero.** The new process starts with fresh metrics. Prometheus treats this as a counter reset, so `rate()` and `increase()` handle it, but raw counter values drop.
- **Requests still draining in the old process are not scrapeable.** After the handover, scrapes reach the new process only, so requests that finish in the old process during its grace period are missing from the metrics. Gauges such as `flow_in_flight_requests` and `flow_active_streams` describe the new process only.

Zero-downtime upgrades are Linux only; see [Operations](upgrades.md).
