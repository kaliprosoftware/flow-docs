# Troubleshooting

> **Operations:** [Running](README.md) • [Upgrades](upgrades.md) • [Sizing](sizing.md) • [Logging](logging.md) • [Metrics](metrics.md) • [Troubleshooting](troubleshooting.md)

Find the cause of a status code, a connection that breaks, or a Flow that does not start.

| You see | Go to |
|---|---|
| `502` | [502: no answer from a backend](#502-no-answer-from-a-backend) |
| `503` | [503: license or token check](#503-license-or-token-check) |
| `401`, `403` | [401 and 403: refused](#401-and-403-refused) |
| `429`, `413` | [429 and 413: over a limit](#429-and-413-over-a-limit) |
| `400`, `405`, `426`, `501` | [400, 405, 426 and 501: not accepted on this route](#400-405-426-and-501-not-accepted-on-this-route) |
| No status, or a connection that breaks | [Connections that fail or break](#connections-that-fail-or-break) |
| Flow stops right after it starts | [Flow does not start](#flow-does-not-start) |

## Who answered

First find out whether the status comes from your backend or from Flow. Backend answers pass through Flow, so a `403` or `502` can be your backend's own.

| Look at | It is Flow if |
|---|---|
| The `Server` header | It is `Flow` |
| The body | It is JSON with one of the `error` values [listed here](behavior.md#responses-flow-generates). A `502` with no body can be Flow too. |
| The request record of [`file-log`](../policies/file-log.md) | `denied_by` has a value. It names the cause, and is the surest way to tell. |
| [Metrics](metrics-queries.md) | The label is `source="flow"` |

If you have none of these yet, run Flow with [`--log-level debug`](../configuration/cli.md) and repeat the request. The log then says which route matched, and why a request was refused.

On a gRPC route, Flow's own errors are gRPC statuses instead. See [Errors Flow produces on a gRPC route](../data-plane/grpc.md#errors-flow-produces-on-a-grpc-route).

## 502: no answer from a backend

| Body | `denied_by` | Cause | What to do |
|---|---|---|---|
| `no_route_matched` | `no-route-matched` | No route fits the path, header or server name | Compare the request with your [`match` blocks](../configuration/routing.md). Add a route for `/` to catch the rest. |
| Empty | `upstream-unavailable` | The backend refused the connection, closed it, did not answer in time, or its certificate was not accepted | See [A backend that fails](#a-backend-that-fails) |
| Empty | `no-reachable-backend` | The hostname has no addresses | See [DNS troubleshooting](../configuration/dns.md#troubleshooting) |
| Empty | `h2-only-downgrade-refused` | The backend does not offer HTTP/2 | See [A backend that does not offer HTTP/2](#a-backend-that-does-not-offer-http2) |
| Empty | `no-active-connector` | Every connector of the route has `disabled=true` | [Enable one](../configuration/connectors.md#disabled-connectors) |
| `bad_gateway` | `response-size-limit` | The backend's answer is over your limit | Raise [`max-body-size`](../policies/response-size-limit.md), or ask for less data |

### A backend that fails

Call the backend from the machine that Flow runs on, with the address in your configuration:

```bash
curl -v http://10.0.0.5:8080/
```

| Result | Check |
|---|---|
| It fails too | The backend, its port, and firewalls between the two |
| It works, and the backend uses HTTPS | That the connector has `tls-sni`, that the certificate is valid for that name, and that it comes from a CA that Flow trusts or that [`ca-cert-path`](../configuration/connectors.md#protocol-and-tls) names |
| It works, but slow answers fail | `read-timeout-secs` on the [connector](../configuration/connectors.md#tuning) |
| It works with an IPv4 address, and the connector is a hostname | Whether the name also has IPv6 addresses that Flow cannot reach. Set [`ip-version "ipv4"`](../configuration/dns.md#configuring-the-resolver). |

To keep one failed backend from causing errors, see [Handle backend failures](../data-plane/handle-backend-failures.md).

### A backend that does not offer HTTP/2

With `proto="h2-only"`, Flow does not fall back to HTTP/1.1. If the backend does not offer HTTP/2 during the TLS handshake, the answer is a `502`, and the log says:

```text
connector is h2-only but upstream negotiated HTTP/1.1 — refusing to proxy over H1
```

On a route with health checking or a circuit breaker, this line is written at the `debug` level only.

| Your backend | Change |
|---|---|
| Should speak HTTP/2 | Make it offer `h2` in its TLS handshake (ALPN) |
| Can use HTTP/1.1 | `proto="h2-or-h1"` on the connector |
| Speaks HTTP/2 without TLS | `proto="h2-only" allow-h2c=true`, without `tls-sni` |

## 503: license or token check

| `denied_by` | Cause | What to do |
|---|---|---|
| `license-expired` | The license and its grace period have ended | [Renew it](license.md#expiration-and-the-grace-period) |
| `token-auth` | Flow cannot check tokens, because the identity provider cannot be reached | Check that Flow can reach the address in `jwks-uri` or the introspection address. See [When the provider can't be reached](../policies/token-auth.md#when-the-provider-cant-be-reached). |
| `request-termination` | The route is closed on purpose | Remove the [`request-termination`](../policies/request-termination.md) filter |

## 401 and 403: refused

| Status | `denied_by` | Cause | What to do |
|---|---|---|---|
| `401` | `token-auth` | The token is missing or not valid | Read the `WWW-Authenticate` header: see [If you get a 401 with a token](../data-plane/secure-an-api.md#if-you-get-a-401-with-a-token) |
| `401` | `rate-limit` | The limit counts by client, and the token does not say who the client is | See [Who the client is](../policies/token-auth.md#who-the-client-is) |
| `403` | `ip-restriction` | The client's address is denied, or not in the allow list | Check the [lists](../policies/ip-restriction.md). If everyone is refused behind a load balancer or CDN, set the [real client IP](../configuration/system.md#real-client-ip). |

## 429 and 413: over a limit

| Status | Cause | What to do |
|---|---|---|
| `429` | More requests than the rate limit allows | Wait for the seconds in `Retry-After`. If normal clients get it, [choose other numbers](../policies/rate-limiting.md#choose-the-numbers). If all clients get it together behind a load balancer or CDN, set the [real client IP](../configuration/system.md#real-client-ip). |
| `413` | The upload is over `max-body-size` | Raise the [request size limit](../policies/request-size-limit.md), for this route only if you like |

## 400, 405, 426 and 501: not accepted on this route

| Status | `error` | Cause | What to do |
|---|---|---|---|
| `400` | `protocol_not_allowed` | The client's protocol is not in `allowed-protocols` | Add it to the [route](../configuration/routes.md), for example `"h2"` |
| `400` | `grpc_requires_http2` | An HTTP/1.1 request on a gRPC route | Use a gRPC client |
| `400` | `bad_request` | The rate limit counts by something the request does not have, such as a header | See [When there is nothing to count by](../policies/rate-limiting.md#when-there-is-nothing-to-count-by) |
| `400` | None | The request is not valid HTTP, or its [headers are too large](behavior.md#header-size) | Check the client |
| `405` | `method_not_allowed` | The method is not in `allowed-methods`. The `Allow` header lists those that are. | Add it to the route |
| `426` | `upgrade_required` | Plain HTTP on a route that only accepts TLS | Use `https://`, or [redirect](../policies/redirect.md) clients to it |
| `501` | `not_implemented` | The method is not a standard HTTP method | Use a standard one |

## Connections that fail or break

| You see | Likely cause | What to do |
|---|---|---|
| Connection refused | Flow is not running, or listens only on this machine (`127.0.0.1`) | Check the [listener](../configuration/listeners.md) address. `0.0.0.0` accepts other machines. |
| The TLS handshake fails | The certificate has expired, or was renewed after Flow started | [Restart or upgrade](behavior.md#configuration-changes) Flow, which then reads the new one |
| A WebSocket closes after 60 seconds | The client was quiet | Set [`downstream-read-timeout "None"`](../data-plane/streaming-and-websocket.md) on the route |
| A stream ends when it is quiet | `read-timeout-secs` on the connector | Remove it for [streams](../configuration/routes.md#choosing-timeouts-by-traffic-type) |
| A download stops part-way, after a `200` | It went over the [response size limit](../policies/response-size-limit.md), or the backend closed the connection | Raise the limit, or check the backend |
| Open streams end when Flow restarts | The shutdown timeout is over | Let clients reconnect, or raise [`shutdown-timeout-secs`](README.md#stopping-flow) |

## Flow does not start

Check the file first. This finds most problems, and shows the line:

```bash
flow --config-kdl /etc/flow/config.kdl --validate-configs
```

| Flow says | What to do |
|---|---|
| A message with a line of your configuration | Correct that line. The [configuration reference](../configuration/README.md) has every setting. |
| `license: invalid — refusing to start` | See [license problems](license.md#common-problems) |
| `cannot bind configured listeners` | Another program uses the port, or ports below 1024 need more rights. The message lists each address. |
| `Daemonize commanded but no pid file set!` | Set [`pid-file`](README.md#running-in-the-background) to an absolute path |
| `Upgrade is only supported on linux!` | Start without `--upgrade`. See [Zero-downtime upgrades](upgrades.md). |

If Flow runs but does not appear on the control plane, see [If a data plane does not connect](../control-plane/README.md#if-a-data-plane-does-not-connect).
