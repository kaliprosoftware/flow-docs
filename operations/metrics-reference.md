# Metric list

> **Metrics:** [Setup](metrics.md) • [Security](metrics-security.md) • [Metric list](metrics-reference.md) • [Queries](metrics-queries.md)

Every metric Flow exposes, with its labels, and how many series to expect. To turn metrics on, see [Metrics](metrics.md).

## What is exposed

All names start with `flow_`. Durations are in **seconds** (Flow measures in microseconds internally, so sub-millisecond values appear as small decimals such as `0.000180`), sizes are in bytes, and counters end in `_total`.

### Labels

| Label | Values |
|---|---|
| `service` | The service name from your config. |
| `route` | The route's `name`, or `unmatched` for requests that matched no route (see below). |
| `method` | `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `HEAD`, `OPTIONS`, `CONNECT`, `TRACE`, or `other`. |
| `status_class` | `1xx`, `2xx`, `3xx`, `4xx`, `5xx`, or `none` (no response was written, for example the client disconnected first). |
| `source` | Who produced the response the client received. `upstream`: a backend answered (any status, including a backend 5xx). `flow`: Flow answered without an upstream response: a policy rejection (rate limit, authentication, IP restriction), `405`/`501`, no matching route, [request termination](../policies/request-termination.md), a cache hit, a failed upstream connection, or a response refused by [Response size limit](../policies/response-size-limit.md). |

Every route has a required, unique-per-service [`name`](../configuration/routes.md#name-required), which is what the `route` label carries. Requests that match no route (and `405`/`501` responses, which are decided before a route is chosen) are counted under `route="unmatched"` for their service. `unmatched` is a reserved name and cannot be used for a route.

### Requests and latency

Always on when metrics are enabled. The **per-phase breakdown** histograms — response-header,
upstream, client-transfer and connect — are the exception: they require `groups { latency-breakdown
true }` (see [Optional groups](#optional-groups)). The whole-request duration and Flow's own
overhead are always recorded.

| Metric | Type | Labels | What it measures |
|---|---|---|---|
| `flow_requests_total` | counter | `service`, `route`, `status_class`, `method`, `source` | Finished requests. A series appears the first time that combination occurs. |
| `flow_in_flight_requests` | gauge | `service` | Requests being handled right now. Returns to 0 when idle, including after errors and client disconnects. |
| `flow_request_duration_seconds` | histogram | `service`, `route` | The whole request: arrival until the client finished downloading the response. **Not recorded for [streams](#streams-sse-and-websocket).** |
| `flow_overhead_duration_seconds` | histogram | `service`, `route` | Whatever is left of the request after subtracting upstream, client transfer and upstream connection setup. For a normal proxied request that is Flow's own work, so it is the number to watch to see what Flow adds, but it is a remainder, not a direct measurement: see [Where the time goes](metrics-queries.md#where-the-time-goes-and-where-it-can-mislead). |
| `flow_response_header_duration_seconds` | histogram | `service`, `route` | **Requires `groups { latency-breakdown }`.** From request arrival until Flow had finished its response-side work and the response headers were ready to send. Upstream responses only. |
| `flow_client_transfer_duration_seconds` | histogram | `service`, `route` | **Requires `groups { latency-breakdown }`.** From headers ready until the body was sent to the client. Large for big downloads and slow clients. Upstream responses only. |
| `flow_upstream_duration_seconds` | histogram | `service`, `route` | **Requires `groups { latency-breakdown }`.** The backend round trip as Flow sees it: from the start of the upstream-request phase (the `upstream-request` policies run first) until the response headers arrive. It includes sending the request, backend processing and the network, but not connection setup and not the response body. Connection setup is measured separately in `flow_upstream_connect_duration_seconds`, and it happens before this window opens. The response body is part of `flow_client_transfer_duration_seconds`: it is read from the backend and written to the client as one stream, and Flow does not time the two sides separately, so there is no backend-only body time. Recorded only when a backend answered with headers. |
| `flow_upstream_connect_duration_seconds` | histogram | `service`, `route`, `reused` | **Requires `groups { latency-breakdown }`.** Time to get a connection to the backend: a pool checkout when `reused="true"`, a TCP/TLS handshake when `reused="false"`. Connection setup is excluded from `flow_overhead_duration_seconds`, so a cold handshake never looks like Flow being slow. |

`flow_overhead_duration_seconds` uses its own bucket upper bounds, in seconds: 0.000005, 0.00001, 0.00002, 0.00003, 0.00004, 0.00005, 0.000075, 0.0001, 0.00015, 0.00025, 0.0005, 0.001, 0.0025, 0.005, 0.01, 0.025, 0.1 (and `+Inf`). Flow's own overhead is usually tens of microseconds, so the buckets are concentrated below a millisecond; a rarer stall beyond 100 ms lands in `+Inf` and still shows in the mean (`sum`/`count`).

The other duration histograms (`flow_request_duration_seconds`, `flow_upstream_duration_seconds`, `flow_response_header_duration_seconds`, `flow_client_transfer_duration_seconds`, `flow_upstream_connect_duration_seconds`) share these upper bounds, in seconds: 0.00005, 0.0001, 0.00025, 0.0005, 0.001, 0.0025, 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10 (and `+Inf`).

The overhead and connect numbers are derived from the same timestamps as the [`timing-header`](../policies/timing-header.md) policy, so `X-Flow-Duration-Us` and these metrics are consistent.

### Streams (SSE and WebSocket)

Long-lived responses would make the request-duration histogram meaningless (a stream lasts minutes or hours), so Flow tracks them in their own family. A response is a stream when it is:

- `101 Switching Protocols` (`kind="websocket"`), or
- `Content-Type: text/event-stream` (`kind="sse"`), over HTTP/1.1 or HTTP/2. MCP over SSE falls in here.

Detection needs no configuration. gRPC is **not** treated as a stream, because most gRPC calls are short unary calls; gRPC traffic stays in the ordinary request metrics. An error that Flow itself sends to a gRPC call is also an HTTP 200, so it counts as `status_class="2xx"` with `source="flow"`; see [gRPC](../data-plane/grpc.md#errors-flow-produces-on-a-grpc-route).

A stream still counts in `flow_requests_total` and the overhead histogram (and, with `groups { latency-breakdown }`, the response-header, upstream and connect histograms); it is excluded only from `flow_request_duration_seconds`.

| Metric | Type | Labels | What it measures |
|---|---|---|---|
| `flow_active_streams` | gauge | `service`, `route`, `kind` | Streams open now. The main capacity-planning signal for streaming routes. |
| `flow_stream_duration_seconds` | histogram | `service`, `route`, `kind` | How long finished streams lasted. Buckets: 1 s, 5 s, 15 s, 30 s, 1 m, 2 m, 5 m, 10 m, 30 m, 1 h, 2 h, 4 h. |
| `flow_stream_bytes_total` | counter | `service`, `route`, `kind`, `direction` | Body bytes carried: `in` from the client, `out` to the client. |
| `flow_streams_total` | counter | `service`, `route`, `kind`, `end` | Finished streams by how they ended (below). |

`end` values: `normal` (clean finish), `client` (the client closed or failed), `upstream` (the backend closed or failed), `timeout` (a read or write timeout fired, such as `downstream-read-timeout`), `flow` (an internal error). A WebSocket the client closes cleanly is reported as `normal`; only abrupt closes and failures are attributed to `client` or `upstream`.

Stream series for a route appear when its first stream of that kind starts; routes that never stream export none.

### Size limits

| Metric | Type | Labels | What it measures |
|---|---|---|---|
| `flow_size_limit_blocked_total` | counter | `service`, `route`, `direction`, `action` | Requests and responses blocked by a size limit. `direction` is `request` ([Request size limit](../policies/request-size-limit.md)) or `response` ([Response size limit](../policies/response-size-limit.md)). `action` is `refused` (stopped before any body was passed on: a declared `Content-Length` over the limit, answered `413` for a request or `502` for a response) or `truncated` (the body crossed the limit while it was moving and was cut off). |

A refusal also counts in `flow_requests_total` with `source="flow"`: `5xx` for a response, `4xx` for a request. A cut response keeps the status the client received (usually `2xx`), which is why this metric exists: alert on a rise to catch a client pulling more data than normal. The client's address and identity are not in the labels. The application log has them for each block, at `debug` level. A series appears the first time that combination occurs.

### Optional groups

Turn each on under `metrics { groups { … } }`. All are off by default and register nothing when off.

**`dns`**: per-hostname series for connectors that use [DNS discovery](../configuration/dns.md). A connector with `discovery "Static"`, or one that is an IP literal, never refreshes and exports nothing.

| Metric | Type | Labels | What it measures |
|---|---|---|---|
| `flow_dns_resolved_addresses` | gauge | `hostname` | Addresses currently resolved for the name. `0` after the backend set was cleared (see [`empty-answer-threshold`](../configuration/dns.md)). |
| `flow_dns_refresh_failures_total` | counter | `hostname`, `kind` | Refreshes that did not produce a fresh address set. `kind` is `empty_answer` (the answer held no addresses), `nxdomain` (NXDOMAIN or no records), or `transient` (timeout, SERVFAIL or I/O error; the last-known-good set is always kept). |
| `flow_dns_last_success_timestamp_seconds` | gauge | `hostname` | Unix time of the last successful refresh; `0` until the first success. `time() - flow_dns_last_success_timestamp_seconds` is how old the served address set is. |

A failed refresh leaves `flow_dns_resolved_addresses` unchanged, because Flow keeps serving the last-known-good addresses until the failure threshold is reached.

**`bandwidth`**:

| Metric | Type | Labels | What it measures |
|---|---|---|---|
| `flow_bandwidth_bytes_total` | counter | `service`, `route`, `direction` | Body bytes per route: `in` is the request body read from the client, `out` is the response body written to the client (after any compression). Counts every request, streams included. Headers are not counted. |

**`latency-breakdown`**: the four per-phase latency histograms that decompose where a request's time went — `flow_response_header_duration_seconds`, `flow_upstream_duration_seconds`, `flow_client_transfer_duration_seconds` and `flow_upstream_connect_duration_seconds` (described in [Requests and latency](#requests-and-latency)). Off by default because they are a per-request cost on a high-throughput path and a diagnostic aid rather than a baseline signal: the always-on `flow_request_duration_seconds` (total) and `flow_overhead_duration_seconds` (Flow's own slice) cover SLOs and "is Flow adding latency?" without them. Turn this on when you need to attribute a slow request to the backend, the client transfer, or connection setup.

### Request log

The [`file-log`](../policies/file-log.md) policy adds seven metrics per log destination, all starting with `flow_file_log_`: dropped records, write failures, how full the queue is, and sampling. See [their list](../policies/file-log.md#observability).

### Housekeeping

| Metric | Type | Labels | What it measures |
|---|---|---|---|
| `flow_build_info` | gauge | `version` | Always `1`; the label carries the Flow version. |
| `flow_metrics_errors_total` | counter | none | Requests whose metrics could not be attributed to a known route. Should stay `0`; anything else is a bug worth reporting. |

## Cardinality

The number of series is bounded by your configuration, not by traffic:

- Labels use fixed sets (methods, status classes, sources, stream kinds) and your own service and route names. Nothing from the request (path, host, header values, client address) ever becomes a label.
- Each route exports 40 histogram series from startup (2 histograms of 20 series: the buckets, the sum and the count). With the [`latency-breakdown`](#optional-groups) group it is 140. Add one counter series per `(method, status_class, source)` combination that has actually occurred. Each service adds the same histogram set for its `unmatched` route.
- A route that serves streams adds about 25 series per stream kind it has seen.
- `dns` adds a handful of series per DNS hostname; `bandwidth` adds two per route.

As a rule of thumb, 100 routes cost roughly 4,000 histogram series, or 14,000 with `latency-breakdown`. If that is too many for your Prometheus, reduce the number of routes that need separate names, or leave `latency-breakdown` off, or drop the histograms you do not use with `metric_relabel_configs`.

The overhead of recording is small: the request path performs only atomic operations and allocates nothing once a series exists.

## What the endpoint does not expose

These are not exposed today:

- Per-backend state (healthy, unhealthy, circuit open) and circuit-breaker state as metrics.
- Per-policy metrics (calls, outcomes and duration for individual policies, enabled per policy instance), cache hit/miss counters, and authentication failures as their own count. Size-limit blocks, request and response, are counted; see [Size limits](#size-limits).

> **Planned:** per-backend and per-policy metrics, and mTLS client-cert verification for the endpoint (TLS and basic/bearer authentication are already available — see [Securing the endpoint](metrics-security.md#securing-the-endpoint)). See [Roadmap](../roadmap.md#observability).
