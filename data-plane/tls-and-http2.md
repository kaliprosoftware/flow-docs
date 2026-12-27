> **Data plane guides:** [Handle backend failures](handle-backend-failures.md) • [Secure an API](secure-an-api.md) • [Limit traffic](limit-traffic.md) • [Limit by customer plan](limit-by-plan.md) • [TLS and HTTP/2](tls-and-http2.md) • [gRPC](grpc.md) • [Streaming and WebSocket](streaming-and-websocket.md)

# TLS and HTTP/2

Serve HTTPS and HTTP/2 to your clients, and choose separately how Flow talks to your backend. At the end, one address answers clients over both HTTP/1.1 and HTTP/2.

You need Flow and a license file, see [Getting Started](../getting-started/README.md), and `openssl`. The backend is [httpbin.org](https://httpbin.org), a public service that sends back what it receives. Replace it with your own whenever you like.

## 1. Create a certificate

A certificate for `localhost`, only for trying this out:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 30 -subj "/CN=localhost" -keyout key.pem -out cert.pem
```

## 2. Configure Flow

Save this as `tls.kdl` in the same folder:

```kdl
system {
    dns-resolver {
        ip-version "ipv4"
    }
}

services {
    Web {
        listeners {
            "0.0.0.0:8443" cert-path="./cert.pem" key-path="./key.pem" offer-h2=true
        }
        routes {
            route {
                name "web"
                match {
                    path-prefix "/anything"
                }
                allowed-methods "GET"
                allowed-protocols "https" "h1" "h2"
                connectors {
                    // Replace with your own backend's address.
                    "httpbin.org:80"
                }
            }
        }
    }
}
```

- `cert-path` and `key-path` turn on TLS.
- `offer-h2=true` offers HTTP/2. Each client picks the version it supports.
- The connector uses plain HTTP/1.1, whatever the client uses.
- `allowed-protocols` lists what this route accepts. Without `"h2"`, HTTP/2 clients are refused.

Start Flow:

```bash
flow --config-kdl tls.kdl --license-file /path/to/license.json
```

## 3. See it work

```bash
curl -k -s -o /dev/null -w "HTTP/%{http_version} %{http_code}\n" --http2 https://localhost:8443/anything
```

```bash
curl -k -s -o /dev/null -w "HTTP/%{http_version} %{http_code}\n" --http1.1 https://localhost:8443/anything
```

The answers are `HTTP/2 200` and `HTTP/1.1 200`. The backend got HTTP/1.1 both times: Flow translates.

`-k` accepts the test certificate. Leave it out when you use a real one.

## Choose the connection to your backend

It does not depend on what the client uses. Change the connector:

| Your backend speaks | Write |
|---|---|
| HTTP/1.1, no TLS | `"10.0.0.1:3000"` |
| HTTPS | `"api.internal:443" tls-sni="api.internal" proto="h2-or-h1"` |
| HTTPS with a certificate from your own CA | The same, with `ca-cert-path="/etc/flow/ca.pem"` |
| HTTP/2 without TLS (h2c), on a trusted network | `"10.0.0.1:3000" proto="h2-only" allow-h2c=true` |

`tls-sni` turns on TLS, and is the name Flow expects in the backend's certificate. `h2-or-h1` uses HTTP/2 if the backend offers it.

To try a backend on your own machine that has a self-signed certificate, turn the certificate check off:

```kdl
connectors {
    "127.0.0.1:3000" tls-sni="localhost" proto="h2-or-h1" verify-cert=false
}
```

Use `verify-cert=false` for development only: Flow then accepts any certificate, including a forged one.

## If you get a 502

| Backend | Check |
|---|---|
| HTTPS | That its certificate is valid for the name in `tls-sni`, and signed by a CA that Flow trusts or that `ca-cert-path` names |
| `proto="h2-only"` | That it really offers HTTP/2. Use `h2-or-h1` if HTTP/1.1 is fine. |

## Reference

### Versions of HTTP

| | Clients to Flow | Flow to the backend |
|---|---|---|
| HTTP/1.1 | Always | The default |
| HTTP/2 over TLS | A listener with a certificate, unless it sets `offer-h2=false` | `tls-sni`, with `proto="h2-or-h1"` or `proto="h2-only"` |
| HTTP/2 without TLS (h2c) | `offer-h2=true` on a listener without a certificate. HTTP/1.1 clients can use the same listener. | `proto="h2-only" allow-h2c=true`, without `tls-sni` |

- **HTTP/1.1** carries one request at a time on a connection, so many concurrent requests need many connections.
- **HTTP/2** carries many requests on one connection. Over TLS, both sides agree on it during the handshake (ALPN), so HTTP/1.1 stays available for those that need it.
- **h2c** has no handshake to agree on the version, so the backend must accept HTTP/2 directly on that port (prior knowledge). Nothing is encrypted: use it on trusted networks only.

A common setup is TLS from clients and h2c to backends on a trusted network. For every combination, see [Protocol and TLS](../configuration/connectors.md#protocol-and-tls).

### Strict HTTP/2 (`h2-only`)

A connector with `proto="h2-only"` must talk HTTP/2 to the backend. If the backend answers over HTTP/1.1 instead (it does not support HTTP/2, it does not advertise `h2` during the TLS handshake, or something in between strips it), Flow returns **502 Bad Gateway** and does not send the request over HTTP/1.1. Some proxies fall back silently; Flow does not, because a silent fallback hides a misconfiguration and costs you the multiplexing you configured for.

With cleartext HTTP/2 (`allow-h2c=true`) there is no negotiation to fall back from: a backend that does not speak HTTP/2 on that port fails to connect.

If HTTP/1.1 is acceptable for the backend, use `proto="h2-or-h1"`:

```kdl
"backend.example.com:443" proto="h2-or-h1" tls-sni="backend.example.com"
```

To diagnose a 502 from an `h2-only` connector, see [Troubleshooting](../operations/troubleshooting.md#a-backend-that-does-not-offer-http2).

## Next steps

- [Listeners](../configuration/listeners.md) and [Connectors](../configuration/connectors.md#protocol-and-tls): every setting
- [`http-to-https.kdl`](../examples/http-to-https.kdl): send clients that use `http://` to `https://`
- [Which protocol should I use?](choose-your-setup.md#which-protocol-should-i-use)
