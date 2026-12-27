> **Configuration:** [Index](README.md) • [system](system.md) • [Services](services.md) • [Listeners](listeners.md) • [Routes](routes.md) • [Connectors](connectors.md) • [Routing](routing.md) • [DNS](dns.md) • [CLI](cli.md)

# Listeners

A listener is a socket Flow accepts client connections on. The node name is the bind
address; TLS is enabled by supplying a certificate and key.

```kdl
listeners {
    "0.0.0.0:8000"
    "0.0.0.0:8443" cert-path="./certs/test.crt" key-path="./certs/test.key" offer-h2=true
}
```

| Attribute | Meaning |
|---|---|
| `cert-path` | PEM certificate. Enables TLS on this listener. |
| `key-path` | PEM private key. Required with `cert-path`. |
| `offer-h2` | Offer HTTP/2 to clients on this listener. Default: `true` with TLS, `false` without. |

The node name can also be the path of a Unix domain socket. Such a listener takes no attributes, so it has no TLS
and no HTTP/2.

### Listener addresses must be unique and bindable

- **No two TCP listeners may share an address**, whether in one service or in different services.
  Two TCP addresses clash when they have the same port and the same IP, or when either one is a
  wildcard (`0.0.0.0` or `::`) on that port. A clash is rejected when the config loads, and the
  error names both services and the line of the first listener:

  ```
  listener 127.0.0.1:8080 of service "B" conflicts with listener 127.0.0.1:8080 of service "A"
  (line 4); two listeners cannot share an address
  ```

  The same port on different specific IP addresses (for example `127.0.0.1:8080` and
  `10.0.0.1:8080`) does not clash.
- **Every TCP listener must be bindable when Flow starts.** Before starting, Flow tries to bind each
  address. If any fails (the port
  is in use, the IP address does not exist on the host, or the port needs privileges), Flow does not
  start and lists every failure:

  ```
  cannot bind configured listeners:
    service "A" cannot listen on 127.0.0.1:19403: Address already in use (os error 48)
    service "B" cannot listen on 192.0.2.1:19405: Can't assign requested address (os error 49)
  ```

  `--validate-configs` checks the clash rule but does not bind anything, so it cannot detect a
  busy port or a missing address. The startup bind check is skipped during a graceful `--upgrade`,
  when the previous process still holds the ports.

### Offering HTTP/2

`offer-h2=true` means **offer HTTP/2 to clients on this listener** — Flow works out how:

- **With TLS**, HTTP/2 is negotiated via ALPN. HTTP/1.1 clients still connect normally.
- **Without TLS**, clients may use **cleartext HTTP/2 (h2c)**. Flow detects it per connection,
  so the *same* listener still serves HTTP/1.1 clients too.

Test a plain h2c listener with:

```bash
curl --http2-prior-knowledge -v http://localhost:8000/   # HTTP/2
curl -v http://localhost:8000/                            # HTTP/1.1
```

#### Two rules to know

> **1. All plain HTTP listeners in one service must agree on `offer-h2`** — set it on all of
> them or none. A mixed set is rejected when the config loads.

> **2. Cleartext HTTP/2 and TLS cannot share a service.** If any plain listener sets
> `offer-h2`, that service must not also have a TLS listener. This combination is rejected
> when the config loads.
>
> The reason: cleartext HTTP/2 is a **service-wide** setting, not a per-listener one. Turning
> it on for a plain listener would also force HTTP/2 onto that service's TLS connections,
> which breaks HTTPS clients still using HTTP/1.1. Flow rejects the config rather than serve
> it incorrectly.

#### When one service has both plain and TLS listeners

This is the common shape, and rule 2 constrains it. Given a service with a plain listener and
a TLS listener, these are your options:

| Plain listener | TLS listener | Valid | What you get |
|---|---|---|---|
| *(omit `offer-h2`)* | *(omit `offer-h2`)*, or `offer-h2=true` | ✅ | Plain: HTTP/1.1 · TLS: HTTP/2, falling back to HTTPS/1.1 |
| *(omit `offer-h2`)* | `offer-h2=false` | ✅ | Plain: HTTP/1.1 · TLS: HTTPS/1.1 |
| `offer-h2=true` | *(either)* | ❌ | Rejected at load — see rule 2 |

**In short: the TLS listener may set `offer-h2` freely; the plain listener may not, so long as
they share a service.** The first row is usually what you want:

```kdl
listeners {
    "0.0.0.0:8000"                                            // HTTP/1.1
    "0.0.0.0:8443" cert-path="…" key-path="…" offer-h2=true   // HTTP/2 via TLS + HTTPS/1.1
}
```

**If you need cleartext HTTP/2 *and* TLS**, use two services — one for each:

```kdl
services {
    Internal {
        listeners {
            "0.0.0.0:8000" offer-h2=true                      // h2c + HTTP/1.1
        }
        routes {
            /* … */
        }
    }
    Public {
        listeners {
            "0.0.0.0:8443" cert-path="…" key-path="…" offer-h2=true
        }
        routes {
            /* … */
        }
    }
}
```

Each service needs its own `routes` block — configuration is not shared between services. Note
that separate services also maintain separate connection pools to your backends, which is worth
knowing if both point at the same upstream.

> ⚠️ Cleartext HTTP/2 is **unencrypted**, exactly like plain HTTP/1.1. Only offer it where plain
> HTTP is already acceptable.

### HTTP/2 connection concurrency and memory

Each downstream HTTP/2 connection is capped at **100 concurrent streams** (requests in flight
on that connection). This is a fixed, sane default — most clients never approach it.

If a client needs more concurrency than one connection's cap allows, it opens **additional**
connections rather than being throttled — this is standard HTTP/2 client behavior, not an
error. Each open connection has a small, fixed memory cost on the Flow side. Under normal
traffic (a handful of connections per client) this is negligible. A client that opens **very
many** simultaneous connections — for example an aggressive load-testing tool pushed well past
its needs — will proportionally increase Flow's memory footprint. This is a property of how
many connections are open, not how many requests per second are flowing through them.

If you are capacity-planning for a workload with unusually high connection counts, budget
roughly **1 MB per open HTTP/2 connection** in addition to Flow's baseline footprint (typically
tens of MB).
