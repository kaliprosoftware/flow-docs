# Circuit breaker

Passively detects failing backends on real request outcomes and temporarily removes them from
the pool, giving them time to recover before traffic resumes.

**Configuration:** `circuit-breaker` is a block inside `load-balance` on a connector — not a
`path-control` filter, and not a route-level block.

```kdl
connectors {
    load-balance {
        selection "RoundRobin"
        circuit-breaker {
            error-threshold-pct 50      // trip when ≥50% of requests fail
            window-secs 60              // over this rolling window
            min-requests 5              // require at least this many requests before tripping
            cooldown-secs 30            // stay Open for this long before sending a probe
            probe-requests 1            // probes allowed at the same time in HalfOpen
        }
    }
    "10.0.0.1:3000"
    "10.0.0.2:3000"
}
```

All fields are optional. Omitting a field uses its default.

The block lives inside `load-balance` and not in `path-control` because it works at the backend selection layer. Policies in `path-control` run after a route is matched but before a backend is chosen, so they do not know which backend will serve the request. Circuit breaking tracks the outcome per backend and gates later requests to that specific backend, which is why it sits beside `selection` and `health-check`.

## Options

| Field | Default | Description |
|---|---|---|
| `error-threshold-pct` | `50` | Integer 1–100. Trip when this percentage of requests in the window return a 5xx or connection failure |
| `window-secs` | `60` | How far back (in seconds) to look when calculating the error rate |
| `min-requests` | `5` | Minimum requests in the window before the circuit can trip — prevents tripping on the first error at startup or after a long idle period |
| `cooldown-secs` | `30` | How long the circuit stays Open before allowing probe requests |
| `probe-requests` | `1` | How many requests may be on their way to the backend at the same time in HalfOpen. The first result decides: a success closes the circuit, a failure opens it again |
| `window-strategy` | `"SlidingWindow"` | How outcomes are tracked — `"SlidingWindow"` (exact, default) or `"TimeBuckets"` (fixed-memory, approximate) |
| `bucket-count` | `10` | Number of time buckets. Only valid with `window-strategy "TimeBuckets"`. Must be ≥ 2 |

## How it works

Circuit breaking tracks real request outcomes per backend. When a backend's error rate exceeds
`error-threshold-pct` over the `window-secs` window (and at least `min-requests` have been
seen), its circuit **opens** and requests go to the other backends of the connector.

After `cooldown-secs` the circuit moves to **half-open**: up to `probe-requests` requests at a time are allowed
through to it, and the rest still go to the other backends. The first successful probe closes the circuit and normal
traffic resumes. Any failure re-opens the circuit and resets the cooldown.

```
Closed ──[error rate ≥ threshold, min_requests met]──> Open
                                                         │
                                              [cooldown elapsed]
                                                         ▼
                                                      HalfOpen
                                                      │       │
                                            [probe ok] [probe fail]
                                                │             │
                                             Closed          Open
```

**What counts as a failure**: HTTP 5xx responses and connection-level failures (timeout, reset,
refused). 4xx responses are not counted — they represent client errors, not backend failures. A request that the
client ends before the backend answers is not counted either.

**In the log**: a circuit that opens is a warning, and one that closes again is an `info` line. Both name the route
and the backend.

Each route has its own circuits. A backend that two routes use can be open on one and closed on the other.

## DNS-resolved connectors: one breaker per address

"Per backend" means per resolved network address, not per connector line. A connector written
as a bare hostname (`"api.example.com:443"`) is [DNS-discovered](../configuration/dns.md) into every A/AAAA
address it resolves to, and each of those addresses gets its own independent circuit — its own
window, its own state. There is no hostname-level aggregation.

This matters for `min-requests` and `error-threshold-pct`: traffic (and failures) to a
DNS-backed connector is spread across its resolved addresses by the load balancer, so a fixed
request budget is diluted N-way rather than landing on one tracked circuit. Two failing
requests against a hostname that resolves to three addresses will likely land on different
addresses — one failure each — and neither crosses a `min-requests 2` threshold on its own, even
though the combined error rate looks like it should have tripped something.

To reason about or test tripping behavior deterministically, pin the connector to a single
static address instead of a hostname, or send enough sustained failing traffic that every
resolved address individually crosses the threshold.

## Fail-open

If no backend is left, because every circuit is open or the others fail their health checks, Flow routes requests
anyway rather than returning 502 to every client. The same applies to a connector with a single backend. This prevents a misconfigured threshold from taking
a service offline entirely. Use `min-requests` to make accidental all-open scenarios less
likely at low traffic.

## Window strategy

Two strategies control how outcomes are tracked:

| Strategy | Memory | Accuracy | Best for |
|---|---|---|---|
| `"SlidingWindow"` (default) | Grows with traffic — ~1.5 MB per backend at 1,000 req/s with a 60 s window | Exact | Most routes — start here |
| `"TimeBuckets"` | Fixed — O(`bucket-count`) regardless of traffic, a few hundred bytes | ±one slot width | Very high-traffic routes (tens of thousands req/s per backend) where bounded memory matters |

With `"TimeBuckets"`, `bucket-count` sets how many slots divide the window. Example: 10 buckets
over 60 seconds gives 10 × 6-second slots. Finer bucket counts give better accuracy at slightly
higher memory cost. Use a `window-secs` that `bucket-count` divides evenly, because slots are whole seconds.

```kdl
circuit-breaker {
    window-strategy "TimeBuckets"
    bucket-count 10
    window-secs 60
}
```

## Tuning

- If the circuit trips too easily, raise `error-threshold-pct` or `min-requests`, or lengthen `window-secs` so brief spikes average out.
- If recovery is too slow, reduce `cooldown-secs`.
- Combine it with [active health checking](health-checking.md), which finds backends that are down before a request reaches them.

## Related

- [Health checking](health-checking.md) — active probes, and how the two work together
- [Policies](README.md)
