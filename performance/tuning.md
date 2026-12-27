# Tuning Flow for performance

> **Looking for the numbers?** See [Performance](README.md) for Flow's measured throughput, latency, and memory.
> **Deciding on a backend transport?** See [Choosing an upstream configuration](README.md#choosing-an-upstream-configuration).

This page explains what limits Flow's throughput and the levers you have to raise it.

## What limits Flow

Flow is **CPU-bound**, not I/O-bound or memory-bound. Memory never mattered; 4 GB is far more
than Flow uses.

The CPU goes mostly to **encryption**. A proxy that terminates TLS from the client and
originates TLS to the backend pays that cost **twice per request** — once to decrypt what the
client sent, once to re-encrypt it for the backend. That double cost, not Flow's routing or
filtering, is what sets the ceiling. Flow's own logic takes about **7–12 µs per request** on average — see
[Flow's own added latency](README.md#flows-own-added-latency).

That gives you two levers: **encrypt less**, or **add cores**.

### Memory

Memory is secondary: CPU saturates first. In the measured configurations resident memory ranged from about 20 to 60 MB (see the [detailed metrics](README.md#full-metrics-at-the-sustained-ceiling)). It grows with the number of concurrent connections, because each connection holds buffers for request and response data. HTTP/1.1 and cleartext HTTP/2 to an HTTP/1.1 backend use less than TLS with HTTP/2 on both hops. Buffer sizes are not tunable; to use less memory, reduce concurrent connections with client-side connection pooling.

### Lever 1 — remove encryption from the backend hop

If Flow and your backend sit inside a trusted network, the backend hop may not need TLS.
Removing it saves a full round of AES-GCM — the [measured throughput](README.md#throughput)
shows encryption costs roughly **20–23%** throughput (about 19% on HTTP/1.1, 23% on HTTP/2), so dropping it on the backend hop
alone (while keeping the client hop as-is) is expected to recover a meaningful fraction of
that, though the exact combined number for "TLS client, cleartext backend" specifically hasn't
been re-measured under the current methodology — treat it as directionally correct, not a
precise figure. For the fully-measured "cleartext on both hops" case with hard numbers, see
[Lever 3](#lever-3--offer-h2c-to-clients-too-when-theyre-also-inside-a-trusted-boundary) below.

Use **h2c** (cleartext HTTP/2):

```kdl
"10.0.0.1:3000" proto="h2-only" allow-h2c=true
```

> ⚠️ **Do not simply delete `tls-sni` and `proto`.** For a backend given as an IP address, that
> leaves you with cleartext HTTP/1.1, which means one request at a time per connection. The extra connection churn cancels out the saving and
> makes your tail latency about **3× worse**. You end up slower than where you started.
>
> `allow-h2c=true` is what keeps HTTP/2 while dropping TLS. Always use it together with
> `proto="h2-only"`. If you remove only `tls-sni`, Flow refuses to start when the backend is an IP
> address, and keeps using TLS when it is a hostname.

**This is a security trade-off, not just a performance one — read
[Choosing an upstream configuration](README.md#choosing-an-upstream-configuration) before adopting
it.**

### Lever 2 — add cores, then add instances

Flow scales **close to linearly with CPU cores**. Both cores saturated evenly in testing, so
going from 2 to 4 vCPU gave ~1.95× the throughput in testing
([measured](README.md#runs-on-2-cpu-cores--and-scales)). Set
`threads-per-service` to your core count:

```kdl
system {
    threads-per-service 4    // on a 4-core machine
}
```

Hyperthreading does not help CPU-bound proxy work — count physical cores, not hyperthreads.

Beyond a single machine, **run several Flow instances behind a load balancer**. Flow keeps no
shared state between requests, so instances scale out horizontally: two instances behind an
L4 load balancer give you roughly twice the capacity of one. This is also how you get
redundancy — a single Flow is a single point of failure.

For most deployments, **scaling out is the right answer** once you approach the ceiling of one
box. It gives you headroom and availability at the same time.

### Lever 3 — offer h2c to clients too, when they're also inside a trusted boundary

If your clients are services you control — not a
browser — and the connection to Flow is also inside a trusted network, offering cleartext
HTTP/2 to clients as well removes encryption from *both* hops and lets HTTP/2 multiplex the
client-facing connection too, not just the backend one:

```kdl
listeners {
    "0.0.0.0:8000" offer-h2=true    // clients speaking h2c connect here; H1 clients still work
}
connectors {
    "10.0.0.1:3000" proto="h2-only" allow-h2c=true
}
```

Flow runs HTTP/2 on both hops either way — encrypted or not, genuinely multiplexed client-to-Flow
and Flow-to-backend, not just on the client-facing side. On the same 2 vCPU class of machine,
sustained over 5-minute runs:

| Both hops | Sustained | Per minute | Mean latency |
|---|---|---|---|
| **TLS + HTTP/2** | ~24,500 req/s | 1.47 million | ~6.7 ms |
| **Cleartext HTTP/2 (h2c)** | ~32,000 req/s | 1.92 million | ~6.7 ms |

Dropping encryption from both hops is worth roughly **30% more throughput**. A 30-minute
endurance run on the cleartext path also confirmed memory stays flat, well under 50 MB, for as
long as the load continues rather than only at the start.

⚠️ **Same security trade-off as the backend hop** — see
[Choosing an upstream configuration](README.md#choosing-an-upstream-configuration) — plus one more
constraint specific to the client side: h2c requires the client to speak HTTP/2 by **prior
knowledge** (no ALPN negotiation, no TLS handshake to negotiate it during). Ordinary web
browsers cannot do this. This lever is only usable when your clients are services you control
and that support prior-knowledge HTTP/2 directly — internal APIs, service-mesh traffic, gRPC
clients — never for public or browser-facing endpoints.
