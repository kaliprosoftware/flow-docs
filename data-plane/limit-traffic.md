> **Data plane guides:** [Handle backend failures](handle-backend-failures.md) • [Secure an API](secure-an-api.md) • [Limit traffic](limit-traffic.md) • [Limit by customer plan](limit-by-plan.md) • [TLS and HTTP/2](tls-and-http2.md) • [gRPC](grpc.md) • [Streaming and WebSocket](streaming-and-websocket.md)

# Limit traffic

Stop one client from using up your API, with a limit on its requests and on the size of its uploads. At the end, too many requests get `429` and a large upload gets `413`, and neither reaches the backend.

You need Flow and a license file, see [Getting Started](../getting-started/README.md). The backend is [httpbin.org](https://httpbin.org), a public service that sends back what it receives. Replace it with your own whenever you like.

## 1. Configure Flow

Save this as `limits.kdl`:

```kdl
system {
    dns-resolver {
        ip-version "ipv4"
    }
}

services {
    Api {
        listeners {
            "0.0.0.0:8080"
        }
        routes {
            route {
                name "api"
                match {
                    path-prefix "/anything"
                }
                allowed-methods "GET" "POST"
                allowed-protocols "http" "h1"
                connectors {
                    // Replace with your own backend's address.
                    "httpbin.org:443" tls-sni="httpbin.org"
                }
                path-control {
                    request-filters {
                        filter kind="rate-limit" key-from="source-ip" \
                            max-tokens=5 refill-qty=1 refill-interval-ms=1000 \
                            max-buckets=10000 threads=2
                        filter kind="request-size-limit" max-body-size="1MB"
                    }
                }
            }
        }
    }
}
```

Each client address can send 5 requests at once, and then 1 more every second:

| Setting | Meaning |
|---|---|
| `max-tokens` | How many requests a client can send at once |
| `refill-qty`, `refill-interval-ms` | How many it gets back, and how often |

The numbers are small so that you can see the limit. For a real API, start from what your busiest normal client needs.

Start Flow:

```bash
flow --config-kdl limits.kdl --license-file /path/to/license.json
```

## 2. See it work

Send 10 requests at the same time:

```bash
for i in $(seq 10); do curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/anything & done; wait
```

About 5 get `200` and the others `429`, with a `Retry-After` header.

Wait 5 seconds, and send an upload of 2 MB:

```bash
head -c 2000000 /dev/zero | curl -s -i --data-binary @- http://localhost:8080/anything
```

The answer is `413`.

## Choose who shares a limit

`key-from` decides what gets its own limit:

| You want a limit for | Use |
|---|---|
| Each client address | `key-from="source-ip"` |
| Each signed-in client | `key-from="client-id"`, after [`token-auth`](secure-an-api.md) |
| Each plan, such as free and pro | `key-from="jwt-claim:<name>"`, after `token-auth`. See [Limit by customer plan](limit-by-plan.md). |
| Everyone together, on some paths | `key-from="uri-group"`, with a `pattern` for the paths. See [Paths](../policies/rate-limiting.md#uri-and-uri-group-paths). |

Two things to know before you go live:

- **Behind a load balancer or CDN,** all requests come from its address, so all clients would share one limit. Tell Flow where to find the real address: see [Real client IP](../configuration/system.md#real-client-ip).
- **With several Flow instances,** each one counts on its own. See [Multiple instances](../operations/behavior.md#multiple-instances) for how to choose the numbers.

## Next steps

- [Rate limiting](../policies/rate-limiting.md): every setting, and how to size a limit
- [Request size limit](../policies/request-size-limit.md) and [Response size limit](../policies/response-size-limit.md)
- [Metrics queries](../operations/metrics-queries.md#security-data): see how many requests are refused
