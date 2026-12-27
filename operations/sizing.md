# Sizing and capacity

> **Operations:** [Running](README.md) • [Upgrades](upgrades.md) • [Sizing](sizing.md) • [Logging](logging.md) • [Metrics](metrics.md) • [Troubleshooting](troubleshooting.md)

Set `threads-per-service` to your **core count**. Hyperthreading does not help CPU-bound
proxy work.

```kdl
system {
    threads-per-service 2   // for a 2-core machine
}
```

## Always run with headroom

Flow is CPU-bound, and past its ceiling it degrades gracefully: the achieved rate flattens into
a plateau and latency rises smoothly, rather than requests failing. That is forgiving, but it
also means there is no error to warn you. The only signs are rising latency and a widening gap
between the rate offered and the rate delivered.

Two operational rules follow from it:

- **Provision below the ceiling, not at it.** Leave real headroom, and scale out before you get
  close to your own measured ceiling.
- **Alert on CPU headroom and on high percentiles (p99/p99.9), not on success rate or median
  latency.** Requests keep succeeding past the ceiling, so a success-rate alert will not fire;
  watch idle CPU and the tail.

**Measure your own workload** rather than relying on published figures — and run each test for
at least 10–15 minutes, because shorter runs overstate capacity.

See **[Performance](../performance/README.md)** for the capacity figures per configuration and how they were
measured, and [Tuning](../performance/tuning.md) for adding cores and running several instances behind a load balancer.
