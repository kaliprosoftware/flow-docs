# Changelog

---

## v0.3.0

### Before you upgrade

- **[Rate limiting](policies/rate-limiting.md#set-max-buckets):** `max-buckets` is now required, except with `key-from="uri-group"`. Flow refuses to start without it, so add it to your `rate-limit` filters first. Before, the default was 1, and with more than one client the limit could stop working without a message.
- **[Rate limiting](policies/rate-limiting.md#options):** Flow now refuses to start when the name of a block, or a setting inside `tiers` or `override-claims`, is misspelled, when `override-claims` has more than one `claim`, or when `missing-tier-status` is not from 400 to 499. Before, it ignored these mistakes: with a misspelled `max-tokens-ceiling`, for example, there was no maximum. Check your file with [`--validate-configs`](configuration/cli.md#--validate-configs) first.
- **[Token authentication](policies/token-auth.md#options):** Flow now refuses to start when `audience`, `required-claims`, `tenant-id-claim`, `scopes-claim` or `roles-claim` is empty, when `introspection-uri` isn't an `http://` or `https://` address, or when `jwks-refresh-secs` is 0. Before, it ignored these mistakes: with an empty `audience`, for example, it accepted tokens for any API. It also logs a warning when you set an option that has no effect in the filter's `mode`.
- **[Header transform](policies/header-transform.md#options):** Flow now refuses to start when the `pattern` of `remove` is empty, or when a `header` line has an unknown setting. Before, an empty `pattern` removed every header, and unknown settings were ignored.
- **[URI transform](policies/uri-transform.md#options):** Flow now refuses to start when `uri` or a query parameter can't be sent as written, for example because it has a space or a `#`, when a parameter has an empty name, when `replacement` uses a group that `pattern` doesn't have, or when a line has an unknown setting. Before, with a space every request got `400`, and a missing group left a part of the path empty.
- **[Request termination](policies/request-termination.md#options):** `status` must now be from 200 to 599, and Flow refuses to start when `headers` sets `Content-Length` or `Transfer-Encoding`, or when a header value or `content-type` isn't valid. Before, a wrong `Content-Length` cut off the body, and values that weren't valid were left out.
- **[File-log](policies/file-log.md#refused-when-the-configuration-loads):** Flow now refuses to start when the name of a block or a setting in a capture line is misspelled, when a header name in `capture-headers` isn't valid, or when two captures have the same `as`. It logs a warning for a setting that changes nothing, such as `sample-rate` without `sampling="sample-rate"`. Before, all of these were ignored or left the record incomplete.
- **[Correlation ID](policies/correlation-id.md#options):** Flow now refuses to start when the filter has a block. Before, the block was ignored.
- **Header transform and request termination:** Flow now logs a warning when a header is listed twice, because only the last value is used, and when a `204` or `304` response has a `message` or `body`, which is never sent.

### New features

- **[Control plane](control-plane/README.md)** (preview): a separate program that shows all your Flow instances in one place. Connect Flow to it with a [`control-plane`](configuration/system.md#control-plane) block in `system`. Off by default, and traffic never depends on it.
- **[Request counts](control-plane/request-counts.md)** (preview): how many requests each group of Flow instances served, per hour and day, in six kinds, and the messages and events inside WebSocket, gRPC and Server-Sent Events streams. On a page, as CSV and through an [API](control-plane/api.md).
- **[Check a configuration](control-plane/check-a-configuration.md)** (preview): a page in the control plane that lists the mistakes in a Flow configuration file, each with its line, before you use it. Also available through the [API](control-plane/api.md#post-apicheck).
- **[Connectors](configuration/connectors.md#multiple-backends):** a route can have several hostnames and several IP addresses as backends, in any order. Flow refreshes each hostname separately and always keeps the IP addresses. Before, Flow refused to start, or never used an IP address that came before a hostname.
- **[Checking a configuration](configuration/cli.md#--validate-configs):** Flow now lists the mistakes it finds in a configuration together, with line numbers, at startup and with `--validate-configs`. Before, it stopped at the first one.

### Fixed

- **[IP restriction](policies/ip-restriction.md):** IPv4 ranges now match IPv4 clients that connect to an IPv6 listener (`[::]`). Before, a `deny` range let them through and an `allow` range rejected them. `trusted-proxies` and the `allow` list of the metrics endpoint had the same problem. A range such as `::/0` now covers IPv6 clients only: add `0.0.0.0/0` for every IPv4 client.
- **[Real client IP](configuration/system.md#real-client-ip):** with `real-ip-source "xff"`, Flow reads every `X-Forwarded-For` header as one list. Before, it read only the first, so a client behind a load balancer that adds its own as a second header could choose the address Flow believed. The backend now gets the whole list too.
- **Real client IP:** with `real-ip-source "xff"`, Flow reads addresses with a port, such as `203.0.113.9:50123`, which some load balancers write. When it can't read an entry, it uses the load balancer's address. Before, it skipped such entries and could believe one that the client sent.
- **[Rate limiting](policies/rate-limiting.md#per-client-limits-from-jwt-claims--override-claims):** a `rate-limit` with `override-claims` that is written after `token-auth`, where it belongs, no longer logs a warning to move it before `token-auth`.
- **[Request termination](policies/request-termination.md):** a `message` with a backslash or a line break is now valid JSON.
- **[Redirect](policies/redirect.md):** with `keep-query` and without `keep-path`, a `/` at the end of `location` is kept.
- **[Health checking](policies/health-checking.md#http2-and-grpc-backends):** each backend is probed with the protocol and TLS settings of its own connector. Before, probes always used HTTP/1.1, so backends that accept only HTTP/2 failed every probe, and every backend of a route was probed with the TLS settings of the first one.
- **[Circuit breaker](policies/circuit-breaker.md#window-strategy):** the default `SlidingWindow` no longer goes through every stored result for each request, which took longer the more traffic a backend had.
- **[Response caching](policies/cache-response.md#bypass-conditions):** a response with several `Cache-Control` or `Vary` headers is not stored when any of them forbids it, such as `private`. Before, only the first one counted, so a private response could be cached and served to someone else.
- **Response caching:** a cache hit returns every value of a repeated header, such as `Content-Security-Policy` or `Link`. Before, only the last one.
- **[Routing](configuration/routing.md):** a route that matches on the host now works for HTTP/2 clients without TLS that send no `Host` header. Before, they got `502`.
- **[Routing](configuration/routing.md#how-ties-are-broken-scoring):** a route that matches on an exact host (`sni`) together with a path or header now wins over less specific routes. Before, it could lose to them, and with `path-prefix "/"` it never matched.
- **[DNS discovery](configuration/dns.md):** a request to a route whose backend name has no addresses gets `502`. Before, it got `500`.
- **[Discovery](configuration/connectors.md#discovery):** with `discovery "Static"`, a hostname that cannot be resolved at startup is not used, and the route answers `502`. Before, its requests went to the same port on the machine Flow runs on.
- **[Forwarded headers](configuration/system.md#forwarded-headers-written-to-upstream):** `X-Forwarded-Host` is now sent for HTTP/2 clients that send no `Host` header.
- **[Connectors](configuration/connectors.md#protocol-and-tls):** `allow-h2c=true` works when the backend is a hostname. Before, Flow refused to start.
- **[gRPC](data-plane/grpc.md#errors-flow-produces-on-a-grpc-route):** when Flow rejects a gRPC call, the request log now says why in `denied_by`, and the control plane no longer counts the call as failed.
- **[gRPC](data-plane/grpc.md#errors-flow-produces-on-a-grpc-route):** a client with TLS that calls a route for gRPC without TLS now gets `FAILED_PRECONDITION`. Before, it got `INTERNAL`, which looks like a fault in Flow.
- **[Responses Flow generates](operations/behavior.md#responses-flow-generates)** now all have the header `Server: Flow`, including JSON errors such as `401` and `429`, and redirects. Before, these had no `Server` header.
- **[File-log](policies/file-log.md):** a tab or another control character in a logged header no longer breaks the JSON line.
- **[Token authentication](policies/token-auth.md#when-the-provider-changes-its-keys):** when your identity provider removes or replaces a key, tokens signed with it are refused after the next key refresh. Before, tokens that Flow had already accepted kept working until they expired.
- **Token authentication:** `public-key-path` and `hmac-secret-path` now work for tokens with a key ID (`kid`). Before, those tokens got `401`.
- **Token authentication:** `client-id-claim` and `tenant-id-claim` can read claims inside an object, and numbers, in JWT mode too.
- **[Circuit breaker](policies/circuit-breaker.md):** a backend with an open circuit no longer gets requests while another backend is available. Before, its circuit opened but it kept its share of the traffic.
- **Circuit breaker:** refused connections, connection errors and timeouts now count as failures. Before, only `5xx` responses did.
- **Circuit breaker:** the log now says when a circuit opens and when it closes.
- **[Health checking](policies/health-checking.md):** when every backend is marked unhealthy, round robin now spreads the requests over all of them. Before, one backend could get them all.

---

## v0.2.0-trial

### New features

#### Policies

- **[Redirect](policies/redirect.md)** — answer a request with an HTTP redirect without calling the backend. `status` is required (`301`, `302`, `303`, `307` or `308`; the page explains each), with `location`, `keep-path`, `keep-query` and `strip-prefix` to build the target from the request, and `upgrade-to-https` (with `https-port`) for http to https. `301` and `308` carry `Cache-Control: max-age=3600` unless `cache-control` says otherwise. A path or query that could change where a browser goes (backslashes, control characters, leading `//`) is never put in a `Location`. Refused at load on gRPC routes and for `upgrade-to-https` on a route that https clients reach; a warning when filters are written after a redirect or an unconditional `request-termination`, since they never run (new for `request-termination` too).

- **[URI transform](policies/uri-transform.md)** — rewrite the path and query string sent to the backend, without changing the client's own request or URL. `uri` (a fixed target), `strip-prefix` (the same `/` boundary rule as Redirect's), a `regex-uri` rule (one pattern/replacement, matched against the request's raw path and query), and `set-query-param`/`remove-query-param` for individual query parameters. Exactly one of `uri`, `strip-prefix` or `regex-uri` may be set; at least one of the five settings is required. Refused at load on gRPC routes, since a gRPC call's path is its procedure name. A rewrite that would produce an invalid request target answers `400` instead of being forwarded.

- **[CORS](policies/cors.md)** — let browser applications on other origins call your APIs. A `cors { }` block on a service (the default for its routes) or a route answers the browser's preflight requests itself, before any filter and without contacting the backend, and adds `Access-Control-Allow-Origin`, `-Allow-Credentials` and `-Expose-Headers` to responses with `Vary: Origin`. Exact origins, `"*"` and subdomain wildcards (`https://*.example.com`, a whole leading label); allowed methods and headers, credentials, `max-age-secs`, `preflight-status`, `allow-private-network`. Flow owns `Access-Control-*` on a route with `cors` (the backend's are replaced), and its own error responses (`401`, `403`, `429`, `413`, request termination, `502`) carry the headers too, so a page can read the real status. `cors { enabled false }` opts a route out of the service's block. Refused at load: no origins, `*` with credentials, a route without `OPTIONS` in `allowed-methods`, gRPC routes, `cors` inside `path-control`; a wildcard origin with credentials loads with a warning.

- **[Response caching](policies/cache-response.md)** — in-memory HTTP response cache per route. Add a `cache-response { }` block to any route. Serves cache hits without contacting the backend; injects `X-Cache-Status: HIT/MISS/BYPASS` on every cached-route response. Configurable TTL, body size limit, total capacity, cacheable status codes and methods, extra key headers. Supports `Vary` header-based variant tracking (up to 64 variants per URL). Per-identity key isolation via `identity-from` — scope the cache namespace to a specific authenticated user (`"client-id"`), tenant (`"tenant-id"`), request header (`"header:<name>"`), or JWT claim (`"claim:<path>"`, including nested claims via JSON Pointer). Absent identity → `BYPASS` with a one-time warning rather than a silent data leak. RFC compliance: `Cache-Control: only-if-cached` returns `504` on a MISS without contacting the upstream (RFC7234 §5.4); upstream `Age` is forwarded correctly so hits reflect total origin age, not just Flow's receipt time (RFC7234 §5.1); `cache-content-types` allowlist restricts storage to specific content-type prefixes (default: allow all). Not accepted on gRPC routes (the key ignores the request message and the `grpc-status` trailers are not stored). A hit carries `Content-Length` for the stored body. The cache is consulted after the request filters, so a hit is only served to a request that passed authentication, IP restriction and rate limiting. Responses with no body (a `204` when listed, an empty `200`) are stored; `HEAD` is stored only when listed in `allowed-methods` (the default is `GET`); `1xx`, `206` and `304` cannot be listed in `cache-status-codes`. A response modifier can be told to recompute itself fresh on a hit instead of its stored value being replayed from the original miss — [Timing header](policies/timing-header.md) does this.

- **[Request size limit](policies/request-size-limit.md)** — reject requests whose body is over `max-body-size` (a number of bytes, or `KB`/`MB`/`GB`) with `413`, before the backend is contacted when the request declares its length, and as the body arrives for chunked and HTTP/2 uploads. Set per service or per route; a route can replace the service limit with `override-service-limit=true`. Every rejection is counted in `flow_size_limit_blocked_total{direction="request"}` and logged. Not accepted on gRPC routes, and not applied to an upgraded WebSocket connection.

- **[Response size limit](policies/response-size-limit.md)** — stop a response whose body is over `max-body-size` from reaching the client, as a safeguard against bulk data extraction through one call. A backend that declares a length over the limit is refused with a `502` before any header is sent; a response that grows past it while streaming (chunked, close-delimited, HTTP/2, SSE, newline-delimited JSON) is cut off. Set in `upstream-response`, per service or per route, with `override-service-limit=true` for a route that needs a larger limit than its service. Every block is counted in `flow_size_limit_blocked_total` and logged. Not accepted on gRPC routes, and not applied to an upgraded WebSocket connection. An over-limit response is never stored by the response cache.

- **[Correlation ID](policies/correlation-id.md)** — inject or preserve a correlation ID on every request. Two generators: `uuid-counter` (unique UUID prefix per worker + monotonic counter suffix, default) and `uuid-v4` (fully random). `trust-incoming=true` (default) reuses an incoming ID, read from `x-request-id` by default, for end-to-end tracing; `trust-incoming=false` always generates a fresh ID. `echo-downstream=true` writes the ID back to the response. The ID is propagated to the upstream on every request regardless of these settings.

- **[Request termination](policies/request-termination.md)** — return a configured HTTP response immediately without calling the upstream. Supports status-only (bare 503), plain `message` (auto-wrapped as `{"message":"..."}`), raw `body` + `content-type` (HTML, XML, custom JSON), optional `trigger` header/query-param for conditional activation, and a `headers { }` block for extra response headers like `Retry-After`. Use cases: maintenance mode, deprecated endpoint sunset, emergency kill switch, static mock responses.

- **[IP restriction](policies/ip-restriction.md)** (replaces `block-cidr-range`) — allow or block requests by source IP address. Supports allow-only mode, deny-only mode, and combined mode (deny wins). Configurable rejection status code and message. Accepts IPv4 and IPv6 CIDR ranges.

- **[Rate limiting](policies/rate-limiting.md)** — unified `rate-limit` policy replacing three separate v0.1.0 policies. Configurable `key-from` dimension (`client-id`, `source-ip`, `uri`, `uri-group`, `header:<name>`, `composite`). Token-bucket algorithm: `max-tokens`, `refill-qty`, `refill-interval-ms`. Bucket capacity and worker threads are set with `max-buckets` and `threads`. Missing-key behavior is configurable per dimension. **JWT claim–based rate limiting** — `key-from="jwt-claim:<name>"` derives the bucket key from a named JWT claim (requires `token-auth` with `expose-claims=true` on the same route). **Subscription tiers** — a `tiers { }` block maps claim values to per-tier token-bucket parameters; `missing-tier "reject"` (default) or `"skip"` controls unknown tiers. **Per-client limit overrides** — `override-claims { claim … }` reads `max-tokens` and `refill-qty` from JWT claims, with operator-enforced ceilings; flat claim names and JSON Pointer nested paths (e.g. `/entitlements/rate/max_tokens`) are both supported.

- **[Token authentication](policies/token-auth.md)** (replaces `jwt-validate`) — unified policy (`token-auth`) supporting
  two modes on the same route:
  - **JWT mode** (`mode "jwt"`): verifies signed tokens against a JWKS endpoint or a
    locally-pinned static key. Multi-issuer, algorithm-pinned per issuer (never read from the
    token), audience validation, required-claims enforcement. Verification results are cached;
    `jwks-required-at-startup` (default `true`) refuses to start if the initial key fetch fails.
  - **Introspection mode** (`mode "introspection"`): validates opaque tokens via an RFC 7662
    introspection endpoint using HTTP Basic authentication. Results are cached by configurable
    TTL.
  - Both modes support identity normalization: `client-id-claim`, `tenant-id-claim`,
    `roles-claim`, `scopes-claim`.
  - `strip-token` (default `true`) removes the token header before forwarding to the upstream,
    so credentials are never sent to backends.
  - `realm` controls the `WWW-Authenticate` challenge returned on `401`.

#### Routing and listeners

- **Per-route downstream timeouts** — two new per-route fields control downstream H1 connection behavior (both no-ops on HTTP/2):
  - `downstream-read-timeout` — overrides the 60-second default downstream HTTP/1.1 read timeout. `"None"` disables it entirely (needed for WebSocket routes); a positive integer sets an explicit cap.
  - `downstream-write-timeout` — caps how long Flow waits for a slow HTTP/1.1 client to accept a write. Flow applies no write timeout by default; set a positive integer to reclaim connections from stalled clients.
  See [Timeouts at a glance](configuration/routes.md#timeouts-at-a-glance) for how these relate to the upstream timeouts, and [Streaming and WebSocket](data-plane/streaming-and-websocket.md).

#### Protocols

- **gRPC support: declared routes and gRPC-native errors.** gRPC is declared, not detected, on both sides of Flow. See [gRPC](data-plane/grpc.md).
  - **Connector:** `proto="grpc"` (cleartext HTTP/2) and `proto="grpcs"` (HTTP/2 over TLS, with `tls-sni`) say which transport the backend uses. They are equivalent to the existing `proto="h2-only"` spellings, which remain valid.
  - **Route:** `allowed-protocols "grpc"` (cleartext clients), `"grpcs"` (TLS clients) or both declare a gRPC route. They imply `POST` and HTTP/2, so `allowed-methods` can be omitted, and they require every connector to be HTTP/2 only.
  - **Wrong transport:** Flow refuses a client on the wrong transport: `426` for a cleartext client on a `grpcs` route, and `400` for TLS on a `grpc` route or for HTTP/1.1.
  - **Errors:** when Flow itself answers a call on a gRPC route (no backend involved), it sends a gRPC response with a real `grpc-status` instead of a JSON HTTP error: `UNIMPLEMENTED` for no route, `UNAVAILABLE` for an unreachable backend, `RESOURCE_EXHAUSTED` for a rate limit, `UNAUTHENTICATED`, `PERMISSION_DENIED`, and `FAILED_PRECONDITION` for a client on the wrong transport. Backend responses are untouched and other routes keep their JSON errors. See [errors Flow produces on a gRPC route](data-plane/grpc.md#errors-flow-produces-on-a-grpc-route).

#### Upstream connections

- **Disabled connectors** — `disabled=true` on a connector marks it never used: not resolved, health checked or chosen. For routes that answer every request themselves (a permanent redirect, a maintenance response). See [Configuration](configuration/connectors.md#disabled-connectors).

- **[Circuit breaking](configuration/connectors.md#circuit-breaking)** — passive per-backend failure detection on real request outcomes. Add `circuit-breaker { … }` inside any `load-balance` block. Three-state machine (`Closed` → `Open` → `HalfOpen`) with configurable error rate threshold, time window, cooldown period, and probe count. Two window strategies: `"SlidingWindow"` (exact, default) and `"TimeBuckets"` (fixed-memory, for high-traffic routes). Fail-open when all backends are tripped. Compatible with `health-check "Active"`.

- **[Active upstream health checking](configuration/connectors.md#health-checking)** — periodic HTTP probes per backend. Enable with `health-check "Active"` in any `load-balance` block. Configurable probe path, interval, timeout, and thresholds for marking unhealthy and recovering. Fail-open: when all backends are unhealthy, requests route anyway rather than failing.

- **[DNS upstream discovery](configuration/dns.md)** — connector addresses can now be hostnames (`backend.internal:3000`) in addition to literal IP:port. Flow re-resolves them on a configurable interval (`dns-interval-secs`) so backends can be updated without a config change or restart. The `system { dns-resolver { … } }` block is optional; without it Flow uses the system resolver. `system.dns-resolver` also accepts `ip-version` (`"ipv4"`/`"ipv6"`/`"dual"`) and `empty-answer-threshold`, and `search-domain`/`ndots`/`timeout-secs`/`attempts` apply with or without custom nameservers. Changes to a hostname's address set are logged. See [DNS Resolution](configuration/dns.md).

#### Client IP and forwarded headers

- **Real client IP resolution** — `real-ip-source` and `trusted-proxies` fields under `system`. All IP-based policies now resolve the effective client IP from `X-Forwarded-For` (or a named header) when set, rather than always using the raw TCP peer address. A trusted-proxy list is required when using XFF — Flow refuses to start without one, preventing IP spoofing. See [Configuration Reference](configuration/system.md#system-block).

- **`X-Forwarded-For` outbound** — Flow writes `X-Forwarded-For`, `X-Forwarded-Proto`, and `X-Forwarded-Host` on every upstream request (on by default). Incoming headers are stripped before injection when the TCP peer is not in `trusted-proxies`, preventing header chain spoofing. A service-level `forwarded { }` block turns any of these off — `forwarded { enabled false }` to send none, or individual `x-forwarded-for` / `x-forwarded-proto` / `x-forwarded-host` / `strip-untrusted` keys. See [Configuration Reference](configuration/system.md#forwarded-headers-written-to-upstream).

#### Observability

- **[Prometheus metrics](operations/metrics.md)** — add `system { metrics { listen "127.0.0.1:9090" } }` to expose `GET /metrics` on its own listener. Per-route request counts (`flow_requests_total`, with a `source` label that separates backend responses from responses Flow produced itself), latency histograms for the whole request, response headers, client transfer, backend round trip, backend connection setup, and the remaining overhead (Flow's own work for a normal request), an in-flight gauge, and a separate family for SSE and WebSocket streams (active streams, lifetime, bytes, how each ended). Optional `groups { dns true }` (per-hostname DNS resolution state) and `groups { bandwidth true }` (bytes in and out per route); `enabled false` turns the endpoint off while keeping the block. `tls cert-path="…" key-path="…"` serves it over HTTPS instead of plain HTTP; `auth { basic … }`/`auth { bearer … }` requires a credential on every scrape, sourced from a file or an environment variable, never inline in the config; `allow { cidr "…" }` restricts which source addresses may scrape at all, checked before `auth`; a non-loopback `listen` with all three absent refuses to load unless `insecure-allow-public true` is explicitly set. See [Metrics](operations/metrics.md).

- **[File-log](policies/file-log.md)** — per-request access logging to a file, `stdout`, or `stderr`. Attach `filter kind="file-log" destination="..."` to any service or route; writes one JSON line per request without ever blocking it. `sampling`: `"all"` (default), `"errors-only"`, `"slow-only"` (a duration cutoff), or `"sample-rate"` (roughly 1 in N). Capture specific headers/query parameters by name, or every one of them raw. Reliability: retries, a circuit breaker, and a watchdog that races a second write attempt against one that's hung rather than waiting on it forever. Choose what happens when a destination's queue fills up: drop the newest record (default) or the oldest batch of queued ones. See [File-log](policies/file-log.md).

- **[Application log](operations/logging.md)** — with `output "file"`, the last line printed to the terminal names the file the log continues in.

### Fixes

#### Operations

- **The shutdown timeout is now configurable and defaults to 25 seconds** (previously fixed at 5 minutes). Set `system { shutdown-timeout-secs N }`. Requests and streams still running after that are cut, including on the old process during an upgrade; raise the value if yours run longer.
- **An expired license now takes effect while Flow is running.** Warnings start 14 days before expiry; after the grace period, new requests get `503` and open streams are closed. Expiry dates are now read in the server's local time instead of UTC. See [Licensing](operations/license.md#expiration-and-the-grace-period).

#### Configuration

- **Configuration errors no longer show the values in your file.** The lines printed with an error have quoted values and comments replaced with `*`; `kind` and `name` stay readable and line numbers are unchanged. The full configuration is also no longer written to the log at `debug` level.

#### Policies

- **Wrong-phase filter error now names the correct phase.** Placing a policy in a block it does not support (e.g. `token-auth` in `upstream-response`) now produces `"filter 'token-auth' is not valid in upstream-response — place it in request-filters"` instead of the misleading `"Unknown upstream response filter: 'token-auth'"`.

#### Routing and listeners

- **Error responses Flow generates carry `Server: Flow`.** Upstream-connect failures, upstream timeouts and other errors produced by Flow itself previously reported a different server name in the `Server` header. Update any check that matches on the old value.

- **`path-prefix "/"` now matches every path.** It previously matched only the exact path `/`, so a route written as a catch-all served nothing else. More specific routes still take precedence. If a config had a `"/"` route alongside other routes, requests that matched no route (and got a `502`) now go to the `"/"` route's backend. A `path-prefix` ending in `/` (such as `"/api/"`), which could never match, is now accepted with the trailing slash removed and a startup warning.

#### Client IP and forwarded headers

- **`X-Forwarded-Proto` is now correct for cleartext HTTP/2.** It was derived from the HTTP version, so clients using cleartext HTTP/2 (h2c) were reported as `https`. It now follows the client's transport: `http` for a cleartext connection, `https` for TLS.

#### Observability

- **`X-Flow-Duration-Us` no longer includes the time to connect to the backend.** Opening a new TCP/TLS connection to the backend used to be counted as Flow overhead, so the first request on a new connection could show a Flow time hundreds of times too high. The header no longer counts connection setup (it is reported separately as `flow_upstream_connect_duration_seconds`); values on requests that open a new backend connection drop, and requests on reused connections are unchanged. See [Timing headers](policies/timing-header.md).

### Config changes / migration

#### Policies

- **`jwt-validate` is replaced by `token-auth`** — the `jwt-validate` policy kind is removed.
  Existing configs must change `filter kind="jwt-validate"` to `filter kind="token-auth"` and
  add `mode "jwt"`. See [Token Authentication](policies/token-auth.md) for the full reference
  and migration example.

- **`block-cidr-range` renamed to `ip-restriction`** — update `kind="block-cidr-range"` to `kind="ip-restriction"` in all configs. No behavior change.

- **`rate-limit` replaces three separate policies** — `rate-limit-single-uri-group`, `rate-limit-multi-source-ip`, and `rate-limit-multi-uri` are removed. Use `kind="rate-limit"` with the appropriate `key-from` value (`uri-group`, `source-ip`, or `uri`). See [Rate limiting](policies/rate-limiting.md).

#### Routing and listeners

- **Listener addresses must now be unique, and Flow refuses to start if one cannot be bound.** Two listeners that share an address (same port with the same IP, or either one a wildcard) are rejected when the config loads, naming both services. Previously both loaded, and the second service silently failed to start after about 30 seconds while Flow kept running. At startup Flow now also tries to bind every listener and exits with a list of failures (port in use, address not present on the host, missing privileges); this check is skipped for `--validate-configs` and `--upgrade`. See [Configuration Reference](configuration/listeners.md#listener-addresses-must-be-unique-and-bindable).

- **Every route now requires a `name`, and service names must be unique.** Add `name "..."` as the first line inside each `route { }`. A route name must be unique within its service (the same name may appear in different services), use lowercase letters, digits, `_`, `.` and `-`, start with a letter or digit, and be at most 63 characters; `unmatched` is reserved. Two services with the same name are now rejected as well (previously both were loaded under the same name). Flow refuses to start on a missing, invalid or duplicate name and reports the line. See [Configuration Reference](configuration/routes.md#name-required).

#### Client IP and forwarded headers

- **`X-Forwarded-Proto` changes for cleartext HTTP/2 clients.** Backends now see `http` for h2c clients, where they previously saw `https`. If a backend redirects or builds URLs from this header, check it. See [Fixes](#fixes).

---

## v0.1.0-trial

### New features

#### Routing and listeners

- **Route matching** on path prefix, path regex, header, SNI and SNI suffix, plus `all` (AND) and `any` (OR) combinators. The best match wins.
- **Per-route limits** on allowed methods and allowed protocols.
- **Plain and TLS listeners**, with `offer-h2` to offer HTTP/2 to clients.
- **Downstream keepalive** — `keepalive-timeout-secs` bounds how long an idle client connection is held open.
- **Route cache sizing** — `route-cache-dynamic-capacity`, set per service.

#### Load balancing and upstreams

- **Selection** — `RoundRobin`, `Random`, `FNV` hash and `Ketama` consistent hashing.
- **Static upstream addresses.**
- **Connector options** — TLS (`tls-sni`, `verify-cert`, `ca-cert-path`), `idle-timeout-secs`, `read-timeout-secs`, `write-timeout-secs`, `h2-ping-interval-secs` and `max-h2-streams`.

#### Protocols

- **Supported protocols.** HTTP/1.1, HTTP/2 over TLS (negotiated with ALPN) and cleartext HTTP/2 (h2c), each on both the client-facing and upstream side, with TLS optional on either hop. See [TLS and HTTP/2](data-plane/tls-and-http2.md).
- **Cleartext HTTP/2** from clients (`offer-h2` on a plain listener, which also serves HTTP/1.1 clients) and to backends (`allow-h2c=true`, which requires `proto="h2-only"` and no `tls-sni`).
- **Strict `h2-only`.** A connector set to `proto="h2-only"` returns `502` if the backend negotiates HTTP/1.1. Use `proto="h2-or-h1"` when HTTP/1.1 is acceptable.
- **HTTP/2 multiplexing by default.** Connectors that speak HTTP/2 allow up to 100 concurrent streams per upstream connection (`max-h2-streams`), so several requests share one connection without any setting. Set it explicitly to override.

#### Policies

- **[Token authentication](policies/token-auth.md)** (`jwt-validate`) — multi-issuer JWT verification against a live JWKS endpoint or a static pinned key, with `exp`, `nbf`, `aud`, `iss` and required-claims checks and a verification cache.
- **IP restriction** (`block-cidr-range`) — allow or deny clients by CIDR range.
- **Rate limiting** — `rate-limit-single-uri-group`, `rate-limit-multi-source-ip` and `rate-limit-multi-uri`.
- **[Header transform](policies/header-transform.md)** (`header-transform`) — remove and/or upsert headers, on requests and responses.
- **[Timing headers](policies/timing-header.md)** (`timing-header`) — adds latency headers to each response so you can see how long Flow took and how long the backend took for the call: `X-Flow-Duration-Us` and `X-Upstream-Duration-Us`, in microseconds. On a [Response caching](policies/cache-response.md) hit, both are recomputed for that request — `X-Upstream-Duration-Us` is always `0` (no backend was contacted) — rather than replaying whatever the original miss recorded.

#### Observability

- **Configurable application log** — set the level (`system.logging.app-log.level`: `error`, `warn`, `info`, `debug` or `trace`, default `info`, or `--log-level`) and write to stdout or to a file (`output "file"` with `log-dir`).

#### Operations

- **Startup license gate** — Flow refuses to start without a valid signed license file, resolved from `--license-file`, `FLOW_LICENSE_FILE` or `./license.json`. Verification is fully offline.
- **Zero-downtime upgrade and daemon mode** (Linux) — `--upgrade` hands over to a new binary without dropping connections, and `daemonize` runs Flow in the background, with `pid-file` and `upgrade-socket`.

#### Configuration

- **Strict validation.** A duplicate block, scalar or attribute is rejected at config load, naming the second occurrence, and an unknown or misplaced connector or listener attribute is an error instead of being silently ignored.
