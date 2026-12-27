> **Configuration:** [Index](README.md) • [system](system.md) • [Services](services.md) • [Listeners](listeners.md) • [Routes](routes.md) • [Connectors](connectors.md) • [Routing](routing.md) • [DNS](dns.md) • [CLI](cli.md)

# `system` block

Process-wide settings.

```kdl
system {
    threads-per-service 2
    shutdown-timeout-secs 25
    daemonize false
    pid-file "/tmp/flow.pidfile"
    upgrade-socket "/tmp/flow-upgrade.sock"
    // ca-file "./config/ca/upstream-ca.crt"

    logging {
        app-log {
            level "info"
            output "stdout"
            // output "file"
            // log-dir "/var/log/flow"
        }
    }

    // Real client IP — required when Flow sits behind a proxy or CDN.
    // trusted-proxies {
    //     cidr "10.0.0.0/8"
    // }
    // real-ip-source "xff"   // or "header:CF-Connecting-IP" etc.

    // dns-resolver { ... }   // see the DNS page

    // Prometheus metrics endpoint (off unless this block is present).
    // metrics {
    //     listen "127.0.0.1:9090"
    //     groups { dns true  bandwidth true }
    // }

    // Report to a control plane (off unless this block is present).
    // control-plane {
    //     url "https://control.example.com"
    //     group-key-file "/etc/flow/group.key"
    // }
}
```

| Setting | Meaning |
|---|---|
| `threads-per-service` | Worker threads per service. Default `8`. Set this to your **core count**. Hyperthreading does not help a CPU-bound proxy. |
| `shutdown-timeout-secs` | How long a graceful stop or upgrade waits for running requests before exiting, in seconds. Default `25`; `0` does not wait. See [Stopping Flow](../operations/README.md#stopping-flow). |
| `daemonize` | Run in the background. If `true`, `pid-file` **must** be set. |
| `pid-file` | Absolute path to the PID file used when daemonizing. |
| `upgrade-socket` | Absolute path to the Unix socket used for zero-downtime upgrades. See [Zero-downtime upgrades](../operations/upgrades.md). |
| `ca-file` | A CA bundle trusted for **all** outgoing upstream TLS connections. Use when every upstream shares one private CA. For per-upstream CAs, use `ca-cert-path` on the connector instead. |
| `metrics` | A Prometheus metrics endpoint on its own `IP:port` listener (`listen`), with `enabled false` to switch it off, `tls cert-path="…" key-path="…"` to serve it over TLS, `auth { basic … }`/`auth { bearer … }` to require a credential, `allow { cidr "…" }` to restrict which source addresses may scrape, and `groups { dns true  bandwidth true  latency-breakdown true }` for optional series. Off unless the block is present. A non-loopback `listen` with `tls`/`auth`/`allow` all absent is refused unless `insecure-allow-public true` is set. See [Metrics](../operations/metrics.md). |
| `control-plane` | Connects Flow to a [control plane](../control-plane/README.md). Off unless present. See [below](#control-plane). |
| `dns-resolver` | How Flow resolves the hostnames of backends. See [DNS](dns.md). |
| `trusted-proxies` | The proxies whose client address header Flow believes, as `cidr` entries. See [Real client IP](#real-client-ip) below. |
| `real-ip-source` | How to resolve the effective client IP. `"peer"` (default), `"xff"` (X-Forwarded-For), or `"header:<name>"` (single named header). Requires `trusted-proxies` when not `"peer"`. See [Real client IP](#real-client-ip) below. |

### `logging.app-log`

Flow's own application log — startup, config validation, warnings, errors, upgrade events.
Not per-request access logging — see [`logging.file-log-destination`](#loggingfile-log-destination)
and [file-log](../policies/file-log.md) below for that. [Logging](../operations/logging.md) covers what each log
carries, what each level means, and what is not logged.

| Setting | Meaning |
|---|---|
| `level` | One of `error`, `warn`, `info`, `debug`, `trace`. Defaults to `info`. Overridable per-invocation with `--log-level`. |
| `output` | `"stdout"` (default) or `"file"`. |
| `log-dir` | A **directory** (not a file path) Flow writes `flow-application.log` into — and one that **must already exist**: Flow does not create it, so a misspelled path cannot quietly become a new empty log directory. Flow refuses to start if it is missing, is not a directory, or cannot be written to. Required when `output` is `"file"`; rejected if set while `output` is `"stdout"`. |

Note the nesting: `app-log` is a child of `system.logging`, **not** of `system`. Placed
directly under `system` it is refused, with a message saying where it belongs.

`output "file"` works with or without `daemonize`. The two are independent — but `daemonize
true` does **not** imply file output: leave `output` at `"stdout"` while daemonizing and the
logs go to a detached stdout, which is to say nowhere. See
[Operations](../operations/README.md#running-in-the-background).

> `upgrade` is deliberately **not** settable in the file — it must be passed on the CLI.

> The **license file** is also not part of this block — like `upgrade`, it's CLI/environment
> only (`--license-file` / `FLOW_LICENSE_FILE`). See [Licensing](../operations/license.md).

### `logging.access-log` (reserved)

An `access-log` block may appear inside `logging`. Flow accepts it without error and does not
read anything inside it. The name is reserved so configs that include it now will not need to
be changed later. This is unrelated to `file-log-destination` below.

### `logging.file-log-destination`

Per-request access logging — the `file-log` policy — writes to one or more named
destinations declared here. Full reference, including named capture, retry and circuit-breaker
behavior: [file-log](../policies/file-log.md).

```kdl
system {
    logging {
        file-log-destination name="access" output="file" path="/var/log/flow/access.log"
    }
}
```

| Setting | Default | Meaning |
|---|---|---|
| `name` | required | The key a `logging { filter kind="file-log" destination="..." }` block resolves against. |
| `output` | `"file"` with a `path`, otherwise `"stdout"` | `"stdout"`, `"stderr"`, or `"file"` (requires `path`). |
| `path` | — | File path. The directory must exist. Required when `output` is `"file"`; rejected with `"stdout"` or `"stderr"`. |
| `queue-capacity` | 10000 | Records held in memory between the request thread and the writer thread before `overflow-policy` decides what happens next. |
| `overflow-policy` | `"reject-newest"` | `"reject-newest"` (drop the new record) or `"evict-oldest"` (drop the oldest queued batch instead) — see [file-log](../policies/file-log.md#queue-overflow). |
| `evict-high-watermark` | 0.9 | `overflow-policy="evict-oldest"` only. Fraction (over 0, at most 1) of `queue-capacity` at or above which a batch eviction runs. Rejected under `"reject-newest"`. |
| `evict-low-watermark` | 0.7 | `overflow-policy="evict-oldest"` only. Fraction (over 0, at most 1, and less than `evict-high-watermark`) a batch eviction stops at. Rejected under `"reject-newest"`. |
| `buffer-bytes` | 65536 | Bytes accumulated before a flush. |
| `flush-interval-ms` | 1000 | Flush at most this long after the first record in a batch, even if the buffer isn't full. |
| `inactive-timeout-ms` | 200 | Flush this long after the *most recent* record if no new one arrives — catches a batch's tail sooner than `flush-interval-ms` once traffic goes quiet. For a low-throughput destination, raise this (or set it close to `flush-interval-ms`) to avoid flushing nearly every record individually — see [file-log](../policies/file-log.md#buffering-and-flush-triggers). |
| `max-retries` | 3 | Retries for a write that fails fast (not one that hangs — see `write-timeout-ms`). |
| `retry-delay-ms` | 100 | Delay between retries, and between recovery probes once retries are exhausted. |
| `write-timeout-ms` | 500 | How long a write is given before a second, independent attempt races it — see [file-log](../policies/file-log.md#write-hangs-the-watchdog-pool). |
| `io-pool-size` | 2 | Bounds how many write attempts (the primary plus any watchdog-spawned fresh ones) can ever be concurrently stuck for one destination — see [file-log](../policies/file-log.md#write-hangs-the-watchdog-pool). |
| `overflow-cooldown-ms` | 5000 | How long after this destination's circuit closes and its queue occupancy drops below `high-watermark` before `errors-only` sampling is no longer forced on every filter pointing at it — see [file-log](../policies/file-log.md#adaptive-sampling). |
| `high-watermark` | 0.9 | Fraction (over 0, at most 1) of `queue-capacity` at or above which `errors-only` sampling is forced, independent of whether the circuit is open — see [file-log](../policies/file-log.md#adaptive-sampling). |
| `capacity-warning-threshold` | 0.8 | Fraction (over 0, at most 1) of `queue-capacity` at or above which a `WARN` is logged — purely observational, never changes sampling — see [file-log](../policies/file-log.md#capacity-warnings). |

### Real client IP

By default Flow uses the raw TCP peer address as the client IP for all IP-based policies
([ip-restriction](../policies/ip-restriction.md), [rate limiting](../policies/rate-limiting.md)
`key-from="source-ip"`, and load-balancing hashing). When Flow sits behind a proxy, CDN, or
cloud load balancer, that peer address is the proxy's address — not the real client's.

Configure `trusted-proxies` and `real-ip-source` to tell Flow where to find the real IP:

```kdl
system {
    trusted-proxies {
        cidr "10.0.0.0/8"              // your LB / proxy CIDR range
    }
    real-ip-source "xff"               // read X-Forwarded-For
}
```

Many CDNs send the client's address in a header of their own:

```kdl
system {
    trusted-proxies {
        cidr "103.21.244.0/22"         // Cloudflare IP range (example)
    }
    real-ip-source "header:CF-Connecting-IP"
}
```

| CDN / proxy | `real-ip-source` value |
|---|---|
| Generic (X-Forwarded-For) | `"xff"` |
| Cloudflare | `"header:CF-Connecting-IP"` |
| AWS CloudFront | `"xff"`, with CloudFront's address ranges in `trusted-proxies` |
| Fastly | `"header:Fastly-Client-IP"` |
| Akamai | `"header:True-Client-IP"` |
| Generic Nginx proxy | `"header:X-Real-IP"` |

The header must contain only an IP address. If it is missing, or contains anything else, such as an address with a port, Flow uses the peer address.

That is for a header you name. `X-Forwarded-For` is a list, and Flow reads it from the end:

- The client is the last address that is not in `trusted-proxies`. An address may have a port.
- If Flow reaches an entry that is not an address, it uses the peer address and ignores everything before that entry.

**`real-ip-source` requires `trusted-proxies`** — Flow refuses to start without it when source
is anything other than `"peer"`. This is a security requirement: a header-based source without
a trusted-proxy list lets any client inject an arbitrary IP and bypass IP-based policies. Only
connections arriving from a declared trusted CIDR will have their forwarded header trusted;
all other connections use the raw TCP peer regardless.

`trusted-proxies` without `real-ip-source` is accepted (the CIDRs are stored but have no effect
until `real-ip-source` is set).

#### Client address behind a TCP load balancer

Flow decides who the client is from the connection's peer address, from `X-Forwarded-For`, or from a header you name (see above). Those work when the thing in front of Flow is an HTTP-aware proxy or
CDN that adds the header.

A load balancer that works at the TCP level, or one that passes TLS through untouched, cannot add an HTTP header. It can
forward the client's address in a **PROXY protocol** header at the start of the connection. Flow does not read that header
today, so behind such a load balancer every connection appears to come from the load balancer, and policies keyed on the
client address ([IP restriction](../policies/ip-restriction.md), per-IP [rate limiting](../policies/rate-limiting.md)) act on the
wrong address.

Until then, either use a load balancer mode that preserves the client's source address, or put an HTTP-aware proxy in front
of Flow and use `X-Forwarded-For`.

> **Planned:** reading the PROXY protocol header from trusted load balancers. See [Roadmap](../roadmap.md#protocols).

### Forwarded headers written to upstream

By default Flow writes `X-Forwarded-For`, `X-Forwarded-Proto`, and `X-Forwarded-Host` to every
upstream request, so backends can see the original client — the same default as Nginx, Envoy and
HAProxy.

| Header | Value |
|---|---|
| `X-Forwarded-For` | Resolved client IP, appended to any existing trusted chain |
| `X-Forwarded-Proto` | `https` or `http` — the protocol of the downstream connection |
| `X-Forwarded-Host` | The host the client asked for: its `Host` header, or `:authority` in HTTP/2 |

**Strip-before-append**: if the TCP peer is not in `trusted-proxies`, any incoming
`X-Forwarded-*` headers are stripped before Flow appends its own values. This prevents a
client from pre-populating the chain to spoof its source IP.

#### Turning it off — the `forwarded` block

A **service-level** `forwarded { }` block controls this. Omit the block and all three headers are
injected (the default above). Turn the whole thing off in one line, or drop individual headers:

```kdl
services {
    MyService {
        forwarded {
            enabled false              // no X-Forwarded-* at all (see security note)
        }

        // ...or granular — omit the block, or any key, to keep the default (true):
        // forwarded {
        //     x-forwarded-host false       // backend sets its own Host; keep the other two
        // }

        listeners {
            ...
        }
        routes {
            ...
        }
    }
}
```

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Master switch. `false` disables the whole block — no headers injected, no incoming headers stripped. The per-header keys are then ignored. |
| `x-forwarded-for` | `true` | Inject `X-Forwarded-For` (the resolved client IP). |
| `x-forwarded-proto` | `true` | Inject `X-Forwarded-Proto` (`http`/`https`). |
| `x-forwarded-host` | `true` | Inject `X-Forwarded-Host` (the host the client asked for). |
| `strip-untrusted` | `true` | Strip incoming `X-Forwarded-*` from an untrusted peer (the strip-before-append guard above). |

This controls only what Flow **emits** to the upstream. It does not change how Flow resolves the
real client IP for routing and policies — that is governed by `real-ip-source` / `trusted-proxies`
([Real client IP](#real-client-ip)) and is independent.

> **Security — pass-through.** `enabled false` (and `strip-untrusted false`) make Flow pass any
> `X-Forwarded-*` headers a client sends **straight through to the backend, unchanged**. A
> malicious client can then set `X-Forwarded-For` to any value and the backend will see it. Only
> turn off stripping when the immediate peer is trusted (a private network, or a sanitizing proxy
> in front of Flow) or the backend ignores these headers. The default (`strip-untrusted true`)
> keeps the safe behavior.

---

### `metrics`

Prometheus endpoint. Off unless the block is present. Full reference, including every rule and error: [Metrics](../operations/metrics.md#turning-it-on).

```kdl
system {
    metrics {
        listen "127.0.0.1:9090"     // required: IP:port, not shared with any service listener
        enabled true                // optional, default true; false = validated but nothing starts
        // tls cert-path="…" key-path="…"   // optional; both or neither — serves HTTPS instead of HTTP
        // auth {                           // optional; exactly one of basic/bearer
        //     bearer token-file="/etc/flow/metrics-token"   // or token-env="VAR"
        // }
        // allow {                          // optional; any number of cidr entries
        //     cidr "10.0.0.0/8"
        // }
        // insecure-allow-public true       // optional, default false; opts out of the refusal
        //                                  // below (only matters if listen is non-loopback and
        //                                  // tls/auth/allow are all absent)
        groups {                    // optional; each group defaults to false
            dns true                // flow_dns_* per-hostname DNS discovery series
            bandwidth true          // flow_bandwidth_bytes_total per route
        }
    }
}
```

| Key | Default | Values |
|---|---|---|
| `listen` | *(required)* | `"IP:port"`, IPv4 or IPv6, port not `0` |
| `enabled` | `true` | `true` / `false` |
| `tls.cert-path` / `tls.key-path` | — | Paths to a PEM cert/key pair; both or neither |
| `auth.basic.username` | — | Required with `basic`; a plain value, not a secret |
| `auth.basic.password-env` / `password-file` | — | Exactly one; see [Metrics](../operations/metrics-security.md#securing-the-endpoint) |
| `auth.bearer.token-env` / `token-file` | — | Exactly one; see [Metrics](../operations/metrics-security.md#securing-the-endpoint) |
| `allow.cidr` | unrestricted | Repeatable; a valid IPv4 or IPv6 CIDR range |
| `insecure-allow-public` | `false` | `true` / `false`; see [Metrics](../operations/metrics-security.md#insecure-allow-public) |
| `groups.dns` | `false` | `true` / `false` |
| `groups.bandwidth` | `false` | `true` / `false` |
| `groups.latency-breakdown` | `false` | `true` / `false` — the four per-phase latency histograms (see [Metrics](../operations/metrics-reference.md#optional-groups)) |

### `control-plane`

Connects this Flow to a [control plane](../control-plane/README.md), which then shows that it is running and how many requests it serves. Off unless the block is present. Traffic does not depend on the connection.

```kdl
system {
    control-plane {
        url "https://control.example.com"
        group-key-file "/etc/flow/group.key"
        // ca-cert-path "/etc/flow/control-ca.pem"
        // group-key-reload-secs 60
        // reconnect-initial-delay-secs 5
        // reconnect-max-delay-secs 60
    }
}
```

| Key | Default | Meaning |
|---|---|---|
| `url` | required | `https://`, a hostname and an optional port, without a path. An IP address is refused, because the certificate is checked against the name. |
| `group-key-file` | — | A file with the key of the data plane group. Either this or the environment variable `FLOW_CONTROL_PLANE_GROUP_KEY`, not both. The key itself is refused in this file. |
| `ca-cert-path` | the CAs the operating system trusts | A PEM file with the CA of the control plane's certificate, for a private CA |
| `group-key-reload-secs` | `60` | How often `group-key-file` is read again |
| `reconnect-initial-delay-secs` | `5` | The longest wait before the first new attempt. It doubles after each failure, and the actual wait is a random part of it. |
| `reconnect-max-delay-secs` | `60` | The upper limit of that wait. Not below `reconnect-initial-delay-secs`. |

Times are whole seconds from 1 to 86400. Flow reads the key and the CA file at startup, and refuses to start if one is missing or not valid. It does not wait for the connection.

> **Preview:** `control-plane`. See [Roadmap](../roadmap.md#control-plane).
