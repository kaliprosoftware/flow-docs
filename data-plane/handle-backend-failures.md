> **Data plane guides:** [Handle backend failures](handle-backend-failures.md) • [Secure an API](secure-an-api.md) • [Limit traffic](limit-traffic.md) • [Limit by customer plan](limit-by-plan.md) • [TLS and HTTP/2](tls-and-http2.md) • [gRPC](grpc.md) • [Streaming and WebSocket](streaming-and-websocket.md)

# Handle backend failures

Keep an API available when one of its backends goes down or starts returning errors. At the end, you stop a backend and see that requests still succeed.

Flow finds failing backends in two ways. This guide turns on both:

| | Finds a backend that |
|---|---|
| [Active health checking](../policies/health-checking.md) | Is down, by sending it a small request every few seconds |
| [Circuit breaker](../policies/circuit-breaker.md) | Fails real requests, even if its health check succeeds |

You need Flow and a license file, see [Getting Started](../getting-started/README.md), and Python 3 for two test backends.

## 1. Start two test backends

Each one answers with its own name:

```bash
mkdir -p a b && echo "backend A" > a/index.html && echo "backend B" > b/index.html
```

Start each in its own terminal:

```bash
python3 -m http.server 3001 --bind 127.0.0.1 --directory a
```

```bash
python3 -m http.server 3002 --bind 127.0.0.1 --directory b
```

## 2. Configure Flow

Save this as `failover.kdl`:

```kdl
services {
    Api {
        listeners {
            "0.0.0.0:8080"
        }
        routes {
            route {
                name "api"
                match {
                    path-prefix "/"
                }
                allowed-methods "GET"
                allowed-protocols "http" "h1"
                connectors {
                    load-balance {
                        selection "RoundRobin"
                        health-check "Active"
                        health-check-path "/"
                        health-check-interval-secs 5
                        circuit-breaker {
                            min-requests 5
                            error-threshold-pct 50
                            cooldown-secs 30
                        }
                    }
                    "127.0.0.1:3001"
                    "127.0.0.1:3002"
                }
            }
        }
    }
}
```

- `health-check-path` must answer with status `200` when the backend is well. For your own service, use its health endpoint.
- The circuit opens when half of the last requests to a backend failed, counted from at least 5 requests in a minute. After 30 seconds, Flow tries the backend again.

Start Flow in a third terminal:

```bash
flow --config-kdl failover.kdl --license-file /path/to/license.json
```

## 3. See it work

Send 10 requests. The two backends take turns:

```bash
for i in $(seq 10); do curl -s http://localhost:8080/; done
```

Now stop backend B with Ctrl-C, and wait 20 seconds. By then, three health checks in a row have failed, and Flow no longer uses it. Send the 10 requests again: every answer comes from backend A.

Start backend B again. After two successful health checks, about 10 seconds, both backends take turns again.

Between the moment a backend goes down and the moment Flow notices, requests sent to it get a `502`. Under traffic, the circuit breaker usually notices before the health check does.

## Choose your settings

| To | Change |
|---|---|
| Notice a backend that is down sooner | Lower `health-check-interval-secs` or `unhealthy-threshold` |
| Keep a backend that only fails now and then | Raise `error-threshold-pct` or `min-requests` |
| Try a failing backend again sooner | Lower `cooldown-secs` |

If every backend fails, Flow still sends the requests to them, so a wrong health check path cannot take your API offline.

## Next steps

- [Health checking](../policies/health-checking.md) and [Circuit breaker](../policies/circuit-breaker.md): every setting and its default
- [Logging](../operations/logging.md#when-a-backend-fails): what Flow writes when a backend fails
- [Metrics queries](../operations/metrics-queries.md): tell errors from your backend and from Flow apart, for alerts
