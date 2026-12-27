# Comparisons

> **New here?** Start with [Getting Started](../../getting-started/README.md) or [Technical Overview](../../getting-started/technical-overview.md)
> **Making a decision?** See [Choose your setup](../../data-plane/choose-your-setup.md)
> **Know what to expect?** See [How Flow Behaves](../../operations/behavior.md)
> **Looking for something specific?** [TLS and HTTP/2](../../data-plane/tls-and-http2.md) • [Configuration Reference](../../configuration/README.md) • [Performance](../../performance/README.md)

Flow measured against other gateways, on identical hardware with an identical workload.

**TL;DR**: Flow is ahead or roughly tied in every configuration — cleartext HTTP/1.1 (no
encryption cost, no HTTP/2 capability gap) is the closest matchup against both Kong and APISIX.
Everywhere TLS or HTTP/2 is involved, Flow's lead widens, up to 4.8× on TLS+HTTP/1.1 against
APISIX.

> **All of Flow's figures below are 5-minute sustained-confirmed.** Every page includes the exact commands to reproduce them. Kong's and KrakenD's are 60-second bursts (see individual pages for caveats); APISIX's are also sustained-confirmed.

These are engineering measurements of **proxy throughput and latency**, not feature comparisons
— each linked page states plainly what it does and does not measure, and includes the exact
commands to reproduce its numbers yourself. See the [glossary](glossary.md) if a term (p99,
sustained ceiling, h2c, ...) is unfamiliar.

Each page also reports the other gateway's own published benchmark, with its setup, side by side
with what we measured: [Kong](kong.md#kongs-published-benchmark),
[APISIX](apisix.md#apisixs-published-benchmark) and [KrakenD](krakend.md#krakends-published-benchmark).

| Comparison | Headline |
|---|---|
| [KrakenD CE](krakend.md) | Flow ~2.42× best-vs-best; 1.25–1.40× on like-for-like HTTP/1.1, 1.70× (TLS) / 2.22× (cleartext) on like-for-like client-H2/backend-H1 |
| [Kong Enterprise](kong.md) | Flow ~1.78× best-vs-best; **roughly tied on cleartext HTTP/1.1** (Kong's side provisional), ahead once TLS/HTTP/2 is introduced (~1.38× TLS, ~1.41× cleartext on the like-for-like HTTP/2 rows) |
| [Apache APISIX](apisix.md) | Flow ~1.68× best-vs-best; 1.12–4.8× depending on configuration, widest gap on TLS+HTTP/1.1 (4.8×), 1.70× (TLS) / 1.26× (cleartext) on like-for-like client-H2/backend-H1 |

## All six configurations, all three competitors

Sustained throughput (req/s), highest offered rate each gateway delivered ~100% of requests at.
Ratio in parentheses is Flow ÷ competitor; "Flow ahead" unless noted.

| Configuration | **Flow** | Kong | KrakenD CE | APISIX |
|---|---|---|---|---|
| TLS + HTTP/1.1 (both hops) | **14,900** | 11,500 (1.30×) | 11,900 (1.25×) | ~3,100 (4.8×) |
| HTTP/2 end-to-end (TLS, Flow only) | **24,500** | **Not supported** | **Not supported** | **Not supported** |
| HTTP/2 (client) + HTTP/1.1 (backend), TLS (no capability caveat) | **18,000** | ~13,000 (1.38×, provisional) | 10,600 (1.70×) | 10,600 (1.70×) |
| Cleartext HTTP/1.1 (both hops) | **18,500** | ~18,000 (**~1.03×, roughly tied**) | 13,200 (1.40×) | ~16,500 (1.12×) |
| HTTP/2 end-to-end (cleartext, h2c, Flow only) | **32,000** | **Not supported** | **Not supported** | **Not supported** |
| HTTP/2 (client) + HTTP/1.1 (backend), cleartext (no capability caveat) | **24,000** | ~17,000 (~1.41×, provisional) | 10,800 (2.22×) | 19,000 (1.26×) |
| **Best configuration of each** | **32,000** | **~18,000 (~1.78×)** | **13,200 (2.42×)** | **19,000 (1.68×)** |

## Throughput by configuration

```text
TLS+HTTP/1.1        Flow    ███████████████████                      14,900
                    APISIX  ████                                     3,100
                    KrakenD ███████████████                          11,900
                    Kong    ██████████████                           11,500

Cleartext H1/H1     Flow    ███████████████████████                  18,500
                    APISIX  █████████████████████                    16,500
                    Kong    ██████████████████████                   18,000
                    KrakenD ████████████████                         13,200

TLS+HTTP/2→H1       Flow    ███████████████████████                  18,000
                    APISIX  █████████████                            10,600
                    KrakenD █████████████                            10,600
                    Kong    ████████████████                         13,000

h2c-client→H1       Flow    ██████████████████████████████           24,000
                    APISIX  ████████████████████████                 19,000
                    Kong    █████████████████████                    17,000
                    KrakenD ██████████████                           10,800

TLS+HTTP/2 both     Flow    ███████████████████████████████          24,500
(Flow only)

h2c both hops       Flow    ████████████████████████████████████████ 32,000
(Flow only)
```

The two end-to-end HTTP/2 rows are Flow-only — none of the three competitors run HTTP/2 to the
backend in these tests, a hard capability gap rather than a slower result; see each page's
HTTP/2 callout for detail. The two client-H2/backend-H1 rows are where all three competitors
already run that exact shape, so those are genuine like-for-like comparisons: Flow's 18,000 and
24,000 are both 5-minute sustained-confirmed, as are APISIX's figures on both rows; Kong's and
KrakenD's are 60-second bursts. Flow's cleartext HTTP/1.1
(18,500) and TLS+HTTP/1.1 (14,900) figures also have 5-minute sustained-run confirmation; Kong's
~18,000 cleartext figure does not yet.

**Which row is relevant to you?** See "Which configuration is like mine?" on each competitor's
page — it maps these six lab configurations to common real-world deployment shapes (TLS
termination at the edge, internal plaintext backends, etc).

Each comparison names its own test setup, hardware, and reproduction commands — see the
individual pages.
