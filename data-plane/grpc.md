> **Data plane guides:** [Handle backend failures](handle-backend-failures.md) • [Secure an API](secure-an-api.md) • [Limit traffic](limit-traffic.md) • [Limit by customer plan](limit-by-plan.md) • [TLS and HTTP/2](tls-and-http2.md) • [gRPC](grpc.md) • [Streaming and WebSocket](streaming-and-websocket.md)

# gRPC

Put Flow in front of a gRPC service. At the end, a call goes through Flow, and a call that Flow refuses comes back as a normal gRPC error.

You need Flow and a license file, see [Getting Started](../getting-started/README.md), [`grpcurl`](https://github.com/fullstorydev/grpcurl), and [Node.js](https://nodejs.org) for a test service. If you have your own gRPC service, skip step 1 and use its address and methods.

## 1. Start a test service

Save this as `hello.proto`:

```proto
syntax = "proto3";
package demo;

service Hello {
  rpc Say (Request) returns (Reply);
}
message Request {}
message Reply { string text = 1; }
```

Save this as `hello.js`. It gives every call the same answer, and needs no packages:

```js
const http2 = require('http2');

const text = Buffer.from('Hello from the backend');
const reply = Buffer.concat([Buffer.from([0x0a, text.length]), text]);
const frame = Buffer.concat([Buffer.from([0, 0, 0, 0, reply.length]), reply]);

http2.createServer().on('stream', (stream) => {
  stream.respond({ ':status': 200, 'content-type': 'application/grpc' }, { waitForTrailers: true });
  stream.on('wantTrailers', () => stream.sendTrailers({ 'grpc-status': '0' }));
  stream.end(frame);
}).listen(50051, '127.0.0.1');
```

Start it in its own terminal:

```bash
node hello.js
```

## 2. Configure Flow

Save this as `grpc.kdl`:

```kdl
services {
    Grpc {
        listeners {
            "0.0.0.0:8080" offer-h2=true
        }
        routes {
            route {
                name "hello"
                match {
                    path-prefix "/demo.Hello"
                }
                allowed-protocols "grpc"
                connectors {
                    "127.0.0.1:50051" proto="grpc"
                }
            }
        }
    }
}
```

- The path of a gRPC call is `/<package>.<Service>/<Method>`, so `path-prefix` selects a service.
- Flow does not guess that traffic is gRPC. You say so twice: `allowed-protocols "grpc"` for the clients, `proto="grpc"` for the backend.
- `offer-h2=true` is needed because gRPC runs over HTTP/2.

Start Flow:

```bash
flow --config-kdl grpc.kdl --license-file /path/to/license.json
```

## 3. See it work

```bash
grpcurl -plaintext -proto hello.proto localhost:8080 demo.Hello/Say
```

The answer contains `"text": "Hello from the backend"`.

Now stop the service with Ctrl-C, and make the same call. Flow answers with the gRPC status `Unavailable`, which gRPC clients understand and can retry.

## Add TLS

Each side is separate:

| Side | Without TLS | With TLS |
|---|---|---|
| Clients to Flow | `allowed-protocols "grpc"` | `allowed-protocols "grpcs"`, and `cert-path` and `key-path` on the listener |
| Flow to the backend | `proto="grpc"` | `proto="grpcs"` with `tls-sni="<name in the certificate>"` |

A complete configuration for TLS to the backend is in [`grpcs-gateway.kdl`](../examples/grpcs-gateway.kdl).

## Before you go live

- **Streaming calls:** do not set `read-timeout-secs` or `write-timeout-secs` on their connector. They close a stream that is quiet for that long.
- **Policies:** authentication, rate limits and IP restriction work on gRPC. Size limits, caching, redirects, CORS and URI changes do not, and Flow refuses to start with them. See [Policies on gRPC](#policies-on-grpc).

## Reference

### Every combination of TLS

| Client to Flow | Flow to backend | Listener | Route | Connector |
|---|---|---|---|---|
| Cleartext | Cleartext | `offer-h2=true` | `allowed-protocols "grpc"` | `proto="grpc"` |
| TLS | Cleartext | `cert-path`, `key-path`, `offer-h2=true` | `allowed-protocols "grpcs"` | `proto="grpc"` |
| Cleartext | TLS | `offer-h2=true` | `allowed-protocols "grpc"` | `proto="grpcs" tls-sni="<name>"` |
| TLS | TLS | `cert-path`, `key-path`, `offer-h2=true` | `allowed-protocols "grpcs"` | `proto="grpcs" tls-sni="<name>"` |

- `allowed-protocols "grpc"` or `"grpcs"` implies `POST` and HTTP/2, so you do not write them. List both to accept either.
- Every connector of a gRPC route must be HTTP/2 only. `proto="grpc"` is the same as `proto="h2-only" allow-h2c=true`, and `proto="grpcs"` the same as `proto="h2-only"` with `tls-sni`.
- For a connector with a hostname, `tls-sni` is optional: Flow uses the hostname.
- If a TLS backend does not offer HTTP/2, Flow answers with an error and does not fall back to HTTP/1.1.
- A service cannot mix a TLS listener and an `offer-h2` listener without TLS.

### Self-signed backend certificates

Flow does not accept a self-signed leaf certificate as a trust anchor in `ca-cert-path`, and the connection fails with a certificate verification error. For a verified hop, use a certificate signed by a CA, and point `ca-cert-path` at that CA. For development with a self-signed certificate, set `verify-cert=false` on the connector, which turns certificate verification off for that backend and logs a warning at startup. Never use it in production.

### Routing gRPC traffic

gRPC uses `POST` with `content-type: application/grpc`. Route by path prefix (the gRPC service name is part of the path) or by the content-type header. The regex below matches `application/grpc` and variants such as `application/grpc+proto`. Several matchers in one `match` block must all match (see [Routing](../configuration/routing.md#implicit-and--multiple-matchers-in-one-match-block)).

```kdl
// Route by service path
match {
    path-prefix "/com.example.UserService"
}

// Route all gRPC to one backend
match {
    header name="content-type" value-regex="^application/grpc"
}
```

### gRPC streaming

gRPC's four stream patterns (unary, server-streaming, client-streaming, bidirectional) all run over HTTP/2 streams. Flow passes them through without modification.

**No downstream timeout configuration needed.** `downstream-read-timeout` has no effect on HTTP/2 connections — the 60-second read timeout only applies to HTTP/1.1 downstream connections. gRPC clients always connect over H2 (h2c or TLS), so long-lived streaming RPCs are never closed by that timer.

Do not set `read-timeout-secs` or `write-timeout-secs` on connectors serving streaming gRPC — those timeouts apply per read/write and will close streaming calls that pause mid-stream.

Timeouts belong to the connector, so when one service mixes call types, give each method its own route. A route that serves only unary calls can set `read-timeout-secs` to catch a hung backend, while the routes for streaming methods leave it unset and use `h2-ping-interval-secs` to detect a dead connection:

```kdl
route {
    name "orders-get"
    match {
        path-prefix "/shop.Orders/GetOrder"
    }
    allowed-protocols "grpc"
    connectors {
        "[::1]:50051" proto="grpc" read-timeout-secs=10 write-timeout-secs=10
    }
}

route {
    name "orders-watch"
    match {
        path-prefix "/shop.Orders/WatchOrders"
    }
    allowed-protocols "grpc"
    connectors {
        "[::1]:50051" proto="grpc" h2-ping-interval-secs=30
    }
}
```

The routes share one connection to the backend, and each keeps its own timeouts.

### Errors Flow produces on a gRPC route

Responses from your backend always pass through unchanged. When **Flow itself** answers instead (it rejected the call, or could not reach the backend), a plain HTTP error would leave a gRPC client guessing a status from the HTTP code. On a route declared with `allowed-protocols "grpc"` or `"grpcs"`, Flow answers in gRPC: HTTP `200`, `content-type: application/grpc`, a `grpc-status` and a `grpc-message`, and no body.

| What happened | gRPC status | `grpc-message` |
|---|---|---|
| No route matches the call | `UNIMPLEMENTED` | No configured route matches this request |
| Backend unreachable, or it did not answer in time | `UNAVAILABLE` | Upstream unavailable |
| Rate limit exceeded | `RESOURCE_EXHAUSTED` | Too many requests |
| Rate-limit key missing from the call | from the status you set: `INTERNAL` for the default `400`, `UNAUTHENTICATED` for `401` | Required request attribute missing, or Authentication required |
| Token missing or invalid | `UNAUTHENTICATED` | the policy's message |
| Authentication service unavailable | `UNAVAILABLE` | authentication service unavailable |
| IP restriction | `PERMISSION_DENIED` | your rejection message, or Access denied |
| `request-termination` with an error status | from the status you set | the status's standard text |
| Client without TLS on a `grpcs` route | `FAILED_PRECONDITION` | This route requires a secure (TLS) connection |
| Client with TLS on a `grpc` route | `FAILED_PRECONDITION` | This route accepts gRPC over cleartext HTTP/2 only |
| License expired while Flow is running | `UNAVAILABLE` | Service Unavailable |

Notes:

- **Rate limits are `RESOURCE_EXHAUSTED`, not `UNAVAILABLE`.** Clients retry `UNAVAILABLE`, which is wrong for a limit.
- **No route is the one case without a declaration to consult.** There Flow looks at the request: an HTTP/2 call with a `content-type` of `application/grpc` gets the gRPC form. Any other request gets the usual JSON error.
- **HTTP/1.1 clients keep the HTTP error.** A gRPC response needs HTTP/2, so an HTTP/1.1 request to a gRPC route still gets `400`.
- **Other routes are unchanged.** Routes that are not declared `grpc` or `grpcs` keep their JSON errors and HTTP status codes.
- **In metrics** these responses are HTTP 200, so they count as `status_class="2xx"`. Filter on `source="flow"` to tell them apart from calls your backend answered.

### Policies on gRPC

Flow's policies (auth, rate limiting, header manipulation) apply to gRPC requests, with these exceptions — Flow refuses to start with any of them on a route declared `grpc` or `grpcs`:

| Policy | Why it is refused on a gRPC route |
|---|---|
| [Request size limit](../policies/request-size-limit.md), [Response size limit](../policies/response-size-limit.md) | A cap on total bytes would cut long streaming calls. |
| [Cache response](../policies/cache-response.md) | Its key ignores the request message (every caller of a method would get the first response) and it does not store the `grpc-status` trailers. |
| [Redirect](../policies/redirect.md) | gRPC clients do not follow HTTP redirects; a redirect has no meaning there. |
| [CORS](../policies/cors.md) | CORS is a browser mechanism; native gRPC has no browser preflight to answer. |
| [URI transform](../policies/uri-transform.md) | A gRPC call's path *is* its procedure name — rewriting it dispatches a different method, almost certainly with an incompatible request/response schema, not just a different URL. |

One note: gRPC metadata (key/value pairs analogous to HTTP headers) arrives as HTTP/2 headers — the `header-transform` policy works on them directly. gRPC trailers (trailing metadata sent after the response body) are passed through unmodified; policies do not run on trailers.

### What has been validated

Tested end to end with a Rust gRPC client and server (the RouteGuide example, which has all four call types):

- Unary, server-streaming, client-streaming and bidirectional-streaming calls through all four client and backend combinations of TLS.
- Bidirectional streams that stay open for over 60 seconds.
- A separate route and timeouts for each call type, with several routes sharing one backend connection.
- Flow's own errors reaching a gRPC client as gRPC statuses: no route, backend unreachable, rate limit, IP restriction, request termination, and a client on the wrong transport (see [Errors Flow produces on a gRPC route](#errors-flow-produces-on-a-grpc-route)).

Not yet validated: gRPC clients and servers written with other libraries (Go, Java), very large messages, client deadlines (`grpc-timeout`) and cancellation, and a write timeout on a server-streaming route under a slow client. Test these in your environment before relying on them. See [Roadmap](../roadmap.md#protocols) for status.

## Next steps

- [Streaming counts](../control-plane/request-counts.md#streaming-counts): see calls, streaming calls and messages on the control plane
- [Choosing timeouts by traffic type](../configuration/routes.md#choosing-timeouts-by-traffic-type)
- [Handle backend failures](handle-backend-failures.md)
