# Performance

> **New here?** Start with [Getting Started](../getting-started/README.md) or [Technical Overview](../getting-started/technical-overview.md)
> **Making a decision?** See [Choose your setup](../data-plane/choose-your-setup.md)
> **Know what to expect?** See [How Flow Behaves](../operations/behavior.md)
> **Tuning for throughput?** See [Tuning Flow for performance](tuning.md)
> **Looking for something specific?** [TLS and HTTP/2](../data-plane/tls-and-http2.md) • [Configuration Reference](../configuration/README.md) • [Routing](../configuration/routing.md) • [Operations](../operations/README.md)

Flow is a **high-throughput, low-overhead** gateway. These are its benchmark results — every figure
was measured on a machine with **just 2 CPU cores**.

## At a glance

| | Flow, on 2 vCPU |
|---|---|
| **Throughput** | **~14,900 – ~32,000 req/s**, depending on protocol and encryption |
| **Flow's own added latency** | **~5–10 µs** median (~7–12 µs mean, ~28–39 µs p99), depending on protocol |
| **CPU** | **2 cores** — scales linearly: ~1.95× the throughput on 4 vCPU ([measured](#runs-on-2-cpu-cores--and-scales)) |
| **Memory** | **~20–60 MB** resident — roughly 9–10× smaller on average than the gateways we compared against |

The rest of this page takes those four in turn, then shows the full measurements and methodology
behind them.

## Throughput

Flow sustains **~14,900 to ~32,000 requests/second on 2 CPU cores**, depending on protocol and
encryption. All rows below come from **the same test methodology, the same hardware, and the same
backend** — the only variable changed between rows is protocol/encryption, so they are directly
comparable to each other.

| Configuration | Sustained (req/s) | Per minute | Per hour | Wall | Mean latency @ knee |
|---|---|---|---|---|---|
| TLS + HTTP/1.1 (both hops, encrypted, no multiplexing) | ~14,900 | ~894K | ~53.6M | ~15,000 | 5.90 ms |
| TLS + HTTP/2 (client) + TLS + HTTP/1.1 (backend) | ~18,000 | ~1.08M | ~64.8M | ~18,200 | 6.00 ms |
| TLS + HTTP/2 (both hops, encrypted, multiplexed) | ~24,500 | ~1.47M | ~88.2M | ~24,600 | 6.73 ms |
| Cleartext HTTP/1.1 (both hops, no encryption, no multiplexing) | ~18,500 | ~1.11M | ~66.6M | ~18,600 | 6.91 ms |
| Cleartext HTTP/2 (client) + HTTP/1.1 (backend) | ~24,000 | ~1.44M | ~86.4M | ~24,000 | 7.16 ms |
| **Cleartext HTTP/2 — h2c** (both hops, no encryption, multiplexed) | **~32,000** | **~1.92M** | **~115.2M** | ~32,500 | 6.66 ms |

```text
Sustained throughput (req/s, 2 vCPU)

TLS+H1 (both hops)                ███████████████████ 14,900
TLS+H2/H1 (client H2, backend H1) ███████████████████████ 18,000
TLS+H2 (both hops)                ███████████████████████████████ 24,500
Cleartext H1 (both hops)          ███████████████████████ 18,500
h2c/H1 (client h2c, backend H1)   ██████████████████████████████ 24,000
h2c (both hops)                   ████████████████████████████████████████ 32,000
```

**Why configuration changes the number.** Encryption costs roughly the same whichever protocol you
use, and multiplexing — even on just the client hop — recovers a meaningful share of that cost; full
end-to-end multiplexing recovers the most. See [the two levers](#the-two-levers-measured-together)
for the full breakdown, and [Choosing an upstream configuration](#choosing-an-upstream-configuration)
to pick one.

**Two backend-only-HTTP/2 configurations are intentionally omitted** — they haven't been measured,
and this page doesn't claim numbers Flow hasn't tested:

- Client TLS+HTTP/1.1 → Flow → backend TLS+HTTP/2
- Client HTTP/1.1 → Flow → backend HTTP/2

## The latency Flow adds

### What the latency numbers include

Every latency figure on this page is **end-to-end, measured at the client**: the whole round trip,
not the time Flow adds. Flow sits in the path **both ways** — it does work on the request as it goes
to the backend *and* on the response as it comes back — so the measured number covers the network on
both hops, Flow's request-side **and** response-side work, the TLS handshakes and record encryption
where TLS is in use, and **the backend's own service time**.

```text
         ├──────────────── measured latency: the whole round trip ────────────────┤

 client ─net─▶  Flow  ─net─▶  backend  ─net─▶  Flow  ─net─▶ client
                 │              │               │
          request-side    backend service   response-side
          Flow work       time              Flow work
          (small)         (largest share)   (small)

 Flow's own work = request-side + response-side — together still a small fraction
```

Two things follow, and both matter when comparing this page with another gateway's numbers:

- **These are not Flow's overhead.** A 6 ms mean does not mean Flow costs 6 ms — Flow's own share
  is about [7–12 µs](#flows-own-added-latency) on average. Flow's share of that round trip is small; the backend
  and the network dominate it.
- **They are measured at the sustained ceiling**, with the machine CPU-saturated (high 80s to
  mid-90s percent busy) — the worst latency each configuration produces while still delivering
  every request. Below the ceiling, latency is lower.

### Flow's own added latency

The numbers in the tables are end-to-end — they include the backend and both network hops. Flow's
**own** contribution is far smaller: the time a request spends inside Flow, measured as the whole
round trip minus the backend's service time and minus the time to acquire the upstream connection.
On the same 2 vCPU machine, across the six protocol setups below, that is about:

| | Flow's own added latency |
|---|---|
| Typical (median) | **~5–10 µs** |
| Average | **~7–12 µs** |
| 90th percentile | **~11–20 µs** |
| 95th percentile | **~17–26 µs** |
| 99th percentile | **~28–39 µs** |

> **Milliseconds vs microseconds.** A **millisecond (ms)** is one-thousandth of a second. A
> **microsecond (µs)** is one-thousandth of a *millisecond* — so **1 ms = 1,000 µs**, and
> **1 second = 1,000,000 µs** (a million). Flow's ~10 µs
> is about **0.01 ms**, while the end-to-end latencies elsewhere on this page are in the single-digit
> **milliseconds** — roughly a thousand times larger. That is the point: Flow's own cost is a tiny
> sliver of what the client experiences.

That is **microseconds against a multi-millisecond round trip** — well under 1% of what the client
sees. It holds steady from light load up to near the throughput ceiling (it is CPU work, not a queue),
with the 99th percentile climbing only as the machine approaches saturation. This is Flow's base
request-forwarding cost with no policies configured; each policy you enable (rate limiting, header
transforms, size limits, and so on) adds its own small cost on top.

The load was generated **closed-loop**: the load generator ran with a bounded worker pool, so a fixed
number of requests are in flight at once, each worker waiting for its response before sending the next.
This holds concurrency steady while the request rate is swept, which is how each configuration's stable
sustained ceiling was found.

Flow's own added latency, by protocol configuration (2 vCPU, bare `/echo`):

| Configuration | Median | Average | 90th percentile | 95th percentile | 99th percentile |
|---|---|---|---|---|---|
| TLS + HTTP/1.1 (both hops) | ~10 µs | ~12 µs | ~20 µs | ~26 µs | ~36 µs |
| TLS + HTTP/2 (client) + TLS + HTTP/1.1 (backend) | ~8 µs | ~10 µs | ~18 µs | ~22 µs | ~36 µs |
| Cleartext HTTP/2 (client) + HTTP/1.1 (backend) | ~8 µs | ~10 µs | ~18 µs | ~21 µs | ~36 µs |
| Cleartext HTTP/1.1 (both hops) | ~9 µs | ~12 µs | ~19 µs | ~25 µs | ~39 µs |
| TLS + HTTP/2 (both hops) | ~6 µs | ~7 µs | ~12 µs | ~18 µs | ~28 µs |
| Cleartext HTTP/2 — h2c (both hops) | ~5 µs | ~7 µs | ~11 µs | ~17 µs | ~28 µs |

The pattern is consistent: the more Flow can multiplex, the less it adds. HTTP/2 on both legs is
Flow's lightest path — about **5 µs median** end-to-end h2c, where more than half of all requests
clear Flow in under 5 µs. For TLS + HTTP/1.1, the median, average and 99th percentile are measured directly
from Flow's per-request timing log. Its 90th and 95th percentiles, and every figure for the other
five configurations, are read from Flow's built-in overhead metric.

## Runs on 2 CPU cores — and scales

Every number on this page was produced on a **2-vCPU** machine. Flow is CPU-bound, and in testing
both cores saturated evenly — there is no single-threaded bottleneck holding throughput back.

- **Scale up (more cores on one box).** Set `threads-per-service` to your core count. Because the
  load spreads evenly across cores, throughput scales **roughly linearly** — measured below.

| Cores | Sustained throughput (h2c both hops) | Per vCPU | CPU busy | Success |
|---|---|---|---|---|
| **2 vCPU** | **~27,700 req/s** | ~13,900 | ~96–98% | 100% |
| **4 vCPU** | **~54,000 req/s** | ~13,500 | ~95% | 100% |

Going from 2 to 4 vCPU gave **~1.95×** the throughput. Both rows come from one scaling campaign
(December 2026): the same Flow build, the same bare `/echo` backend and 14-byte body, cleartext
HTTP/2 on both hops, each run held at the machine's CPU ceiling. The 2-vCPU figure here is lower
than the ~32,000 req/s in the [throughput table](#throughput) because it ran on a different GCP
instance; compare rows within one table, not across tables. Flow's own added latency stayed flat
at ~7 µs mean (~28 µs p99, read from Flow's built-in overhead metric) on 4 vCPU, even at the
ceiling.
- **Scale out (more instances).** Flow keeps no shared state between requests, so instances run
  independently behind an L4 load balancer — two give roughly twice the capacity of one, plus
  redundancy.

For the config and the trade-offs, see
[Tuning Flow for performance](tuning.md#lever-2--add-cores-then-add-instances).

## Memory footprint

Flow's resident memory stayed between **~20 MB and ~60 MB** across every configuration measured —
roughly **9–10× smaller on average** than the gateways compared in [Comparisons](../evaluate/comparisons/README.md).
Memory is never the limit here: CPU saturates first.

It grows with the number of **concurrent connections** (each holds request/response buffers), not
with request rate, and stays flat under sustained load. HTTP/1.1 and cleartext HTTP/2 to an
HTTP/1.1 backend use less than TLS with HTTP/2 on both hops. Per-configuration figures are in the
[full metrics table](#the-detail-behind-the-numbers) below.

## The detail behind the numbers

One number per configuration doesn't tell the whole story — here are the full latency distributions,
how much CPU headroom is left at each ceiling, and memory per configuration, followed by what each
performance lever is worth on its own.

### Full metrics at the sustained ceiling

The **latency and throughput** columns below are from the **same sustained run** that defines each
configuration's ceiling in the [Throughput](#throughput) table above — not a best-case 60-second
burst. The **CPU busy and memory (RSS)** columns are steady-state figures from a later per-protocol
capture on the current build, excluding warmup and ramp.

> **On memory:** the RSS figures below are steady-state resident set measured mid-run under
> sustained traffic, not a bare-minimum figure after a fresh restart. A range is the span of resident
> set observed across the run.

All runs delivered 100% of achieved requests successfully (the two H2 configs marked below
self-throttle a hair under nominal at their ceiling — noted inline).

| Configuration | Sustained | Min | Mean | p50 | p90 | p95 | p99 | Max | CPU busy | Memory (RSS) |
|---|---|---|---|---|---|---|---|---|---|---|
| TLS + HTTP/1.1 (both hops) | 14,900 req/s | 446 µs | 5.90 ms | 4.93 ms | 10.94 ms | 12.41 ms | 15.48 ms | 188.9 ms | ~90% | ~27–30 MB |
| TLS + HTTP/2 (client) + TLS + HTTP/1.1 (backend) | 18,000 req/s | 620 µs | 6.00 ms | 5.50 ms | 9.40 ms | 10.86 ms | 14.16 ms | 92.4 ms | ~87% | ~22.8 MB |
| TLS + HTTP/2 (both hops) | 24,500 req/s* | 617 µs | 6.73 ms | 6.49 ms | 9.60 ms | 10.88 ms | 13.31 ms | 115.8 ms | ~82% | ~26–60 MB |
| Cleartext HTTP/2 (client) + HTTP/1.1 (backend) | 24,000 req/s* | 447 µs | 7.16 ms | 6.87 ms | 11.34 ms | 12.32 ms | 14.05 ms | 30.9 ms | ~88% | ~19.9 MB |
| Cleartext HTTP/1.1 (both hops) | 18,500 req/s | 433 µs | 6.91 ms | 6.83 ms | 10.10 ms | 11.10 ms | 13.41 ms | 31.3 ms | ~93% | ~25.6 MB |
| Cleartext HTTP/2 — h2c (both hops) | 32,000 req/s* | 550 µs | 6.66 ms | 6.52 ms | 9.28 ms | 9.98 ms | 11.25 ms | 44.9 ms | ~84% | ~22–45 MB |

\* Achieved 99.95%, 99.97%, and 99.81% of nominal respectively (h2c-client/H1-backend,
h2c-both-hops, and TLS+H2 in that order) — 100% of the *achieved* rate delivered successfully.
See [the two levers](#the-two-levers-measured-together) for
why the H2 configs self-throttle a hair under nominal at their ceiling.

```text
p99 latency at the sustained ceiling (ms, 2 vCPU)

TLS+H1 (both hops)                ████████████████████████████████████████ 15.48 ms
TLS+H2/H1 (client H2, backend H1) █████████████████████████████████████ 14.16 ms
h2c/H1 (client h2c, backend H1)   ████████████████████████████████████ 14.05 ms
Cleartext H1 (both hops)          ███████████████████████████████████ 13.41 ms
TLS+H2 (both hops)                ██████████████████████████████████ 13.31 ms
h2c (both hops)                   █████████████████████████████ 11.25 ms
```

The general pattern still holds — h2c (both hops), the highest-throughput configuration, also
has the *lowest* p99 — but it's no longer a strict inverse relationship across every row:
h2c-client/H1-backend now sustains the second-highest throughput (24,000) while carrying a
higher p99 (14.05 ms) than lower-throughput configs like cleartext H1 and TLS+H2. That's the
backend-H1 hop's per-connection churn showing up at the tail even though the client hop is
multiplexed — full end-to-end multiplexing (h2c) is what actually delivers both the throughput
and the latency win together; multiplexing only the client hop delivers the throughput without
the same tail-latency benefit.

**Reading these together:** mean and p50 track throughput closely — the busier configurations
(higher rps) also show higher latency at every percentile, since they're running closer to CPU
saturation. p99/mean ratios stay in a tight 1.7×–2.6× band across all six configs, so no single
configuration has a disproportionately worse tail — the whole distribution shifts together with
CPU busy. Max latency in particular is a single outlier per run, not representative; use it to
sanity-check for hiccups, not as an SLA number.

### The two levers, measured together

The two levers in [Tuning Flow for performance](tuning.md) — **connection reuse** (HTTP/2's
multiplexing) and **encryption** — are
independent. A separate, more fully instrumented benchmark measured all four combinations
end-to-end on the same 2-core class of machine, so you can see exactly what each one is worth:

|  | **HTTP/1.1** (one request per connection) | **HTTP/2** (multiplexed) |
|---|---|---|
| **Cleartext** (no TLS) | ~18,500 req/s · 1.11M/min | **~32,000 req/s · 1.92M/min** |
| **TLS** (both hops) | ~14,900 req/s · 0.89M/min | ~24,500 req/s · 1.47M/min |

Reading it two ways:

- **Multiplexing is the bigger lever.** Moving from HTTP/1.1 to HTTP/2 buys **+64–73%** whether
  or not you encrypt (14,900 → 24,500 with TLS, +64%; 18,500 → 32,000 cleartext, +73%). One
  HTTP/2 connection carrying many concurrent requests avoids the per-request connection setup
  that HTTP/1.1 repeats every time. Multiplexing only the client hop (cleartext HTTP/2 client,
  HTTP/1.1 backend — see [Throughput](#throughput)) still recovers a meaningful
  share of that gain on its own, landing at 24,000 — HTTP/2 helps even when only one side of the
  connection uses it, though clearly less than multiplexing both hops.
- **Encryption is the smaller, steadier cost on HTTP/1.1, but grows on HTTP/2.** Turning on TLS
  costs about **−19%** on HTTP/1.1 (18,500 → 14,900) and **−23%** on HTTP/2
  (32,000 → 24,500) — the wider HTTP/2 gap reflects the higher cleartext-h2c ceiling rather than
  a change in TLS's own per-request cost.

The two stack: the fastest cell (cleartext HTTP/2) is about **2.15× the slowest** (TLS + HTTP/1.1),
which is roughly the two levers multiplied together.

**A note on latency:** the HTTP/1.1 rows have *lower* average latency at light load — with one
request per connection, nothing queues behind anything else — but they hit their ceiling much
sooner and their tail latency degrades faster near it — low latency at low load is not the same as
high capacity.

This table and the [Throughput](#throughput) numbers above are the same dataset — this
section just breaks out the two levers (multiplexing, encryption) individually so you can see
what each is worth on its own.

## Tuning Flow for performance

Flow is **CPU-bound**. The ceiling is set mostly by **TLS encryption** — a TLS-terminating,
TLS-originating proxy pays for crypto twice per request — not by Flow's own routing or filtering,
which costs about [7–12 µs per request](#flows-own-added-latency) on average. Memory is never the limit
(~20–60 MB across every configuration).

That leaves three levers to raise throughput — **drop backend encryption**, **add CPU cores**, and
**drop client encryption too** when clients are trusted. Each one, with the config to set it and the
security trade-offs to weigh, is covered in **[Tuning Flow for performance](tuning.md)**.

## Test setup

All figures come from Google Cloud, with **the load generator, Flow, and the backend all in
the same zone and VPC**. They talk over private addresses, so network latency is
sub-millisecond and never a factor in these numbers — what you see is Flow's own cost.

| Role | Machine | CPU | Memory |
|---|---|---|---|
| **Flow** | GCP N2, 2 vCPU | Intel Xeon (Cascade Lake) @ 2.80 GHz | 4 GB |
| **Backend** | separate GCP VM, 4 vCPU | RPS-tuned, dual-protocol echo server | 4 GB |
| **Load generator** | separate GCP VM, 6 vCPU | RPS-tuned | — |

### Backend
The backend is a small HTTP echo service returning a short JSON payload. It was RPS-tuned and
verified to handle far more than Flow's ceiling on its own, so **the backend is never the
bottleneck** in any of these figures.

### Load Generator
Load was generated at a fixed request rate. Rates in the tables above are the confirmed
**sustained** figure — TLS+HTTP/1.1, TLS+HTTP/2 (client) + TLS+HTTP/1.1 (backend), Cleartext
HTTP/2 (client) + HTTP/1.1 (backend), Cleartext HTTP/1.1, TLS+HTTP/2 (both hops), and Cleartext
HTTP/2 (h2c, both hops) were each verified with a 5-minute (or longer) run — a 60-second burst
overstates capacity. The load model (closed-loop,
bounded worker pool) is described under [Flow's own added latency](#flows-own-added-latency) above.

An older, differently-configured measurement appears later in this page (the
[hardware notes](#hardware-notes) section) — it used a different backend, a different load
tool, and a **plain HTTP/1.1 client hop** with only the backend hop set to h2c, a
configuration not present in the tables above. It's labeled where it applies; don't average
its numbers with the headline table's.

## Choosing an upstream configuration

> **Decide this on security grounds first, then optimize within that constraint.**
> The table below ranks configurations by throughput, but throughput is the *last* thing you
> should choose on. An unencrypted backend hop is a security decision — it belongs to your
> threat model, your compliance obligations (PCI-DSS, HIPAA, GDPR and similar regimes may
> require encryption in transit), and your network architecture. **Never adopt h2c for
> performance reasons alone.**

Start by answering: **can traffic on the Flow→backend hop be read by anyone who shouldn't
see it?** That means anyone who could observe the network path — other tenants, other
workloads in the same VPC, an operator with packet capture, or anything traversing a network
boundary you don't control.

- If **yes**, or you're unsure, or you're bound by a compliance regime — **use TLS**. Accept
  the ~14,900–24,500 req/s ceiling (H1 or H2 on the backend hop, see
  [Throughput](#throughput)) and scale out with more instances if you need more.
- If **no** — the hop is genuinely inside a trusted boundary you control — then h2c is
  available, and it's a meaningful win.

| Your backend hop | Configuration | Sustained | Encrypted? |
|---|---|---|---|
| Crosses any untrusted network | `tls-sni="host" proto="h2-or-h1"` | ~24,500 req/s (H2 both hops) / ~18,000 req/s (H2 client only, H1 backend) / ~14,900 req/s (H1 both hops) | ✅ Yes |
| Inside a trusted network you control | `proto="h2-only" allow-h2c=true` | meaningfully higher — see [Lever 1](tuning.md#lever-1--remove-encryption-from-the-backend-hop) (client stays TLS) or ~32,000 req/s if the client hop is also trusted and cleartext (see [Lever 3](tuning.md#lever-3--offer-h2c-to-clients-too-when-theyre-also-inside-a-trusted-boundary)) | ❌ **No** |
| Backend only speaks HTTP/1.1 | `proto="h1-only"` | ~14,900–18,500 req/s depending on client-hop encryption; ~18,000 req/s if the client hop is TLS+HTTP/2; **~24,000 req/s if the client hop is cleartext HTTP/2** | Depends on `tls-sni` |

Note that "inside a VPC" is not automatically "trusted" — a shared VPC, a multi-tenant
cluster, or a network you don't fully control may still warrant encryption. Encryption in
transit is also increasingly expected as a default (zero-trust networking), regardless of
where the traffic flows.

**If in doubt, use TLS and add a core.** Scaling out is cheap; a data breach is not.

## Hardware notes

> Measured on an older configuration (plain HTTP/1.1 client, h2c backend, a different load tool) —
> not one of the [headline configurations](#throughput) above. The comparison itself
> (relative CPU cost between vendors) is expected to generalize; the absolute rate (19,000) is
> specific to that config and hasn't been re-verified under the current methodology.

On identical 2 vCPU machines running the same workload, **AMD (GCP N2D, EPYC Milan) needed
about 5 percentage points less CPU than Intel (GCP N2, Xeon Cascade Lake)** — 86% vs 91% busy
at 19,000 req/s (this configuration's own ceiling).

This is a difference in **raw per-core processing speed** — how much work each core gets done
per clock cycle. It is not specific to any one part of Flow's work; the AMD cores are simply
faster at this workload. (The comparison was run on the cleartext configuration, so encryption
is not what separates them.)

The practical consequence: at the same request rate, the AMD machine has more headroom before
the ceiling. **If you're choosing an instance type for Flow, N2D is the better value.**

Memory is a non-issue at any of these rates.
