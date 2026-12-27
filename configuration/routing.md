# Routing

> **New here?** Start with [Getting Started](../getting-started/README.md) or [Technical Overview](../getting-started/technical-overview.md)
> **Making a decision?** See [Choose your setup](../data-plane/choose-your-setup.md)
> **Know what to expect?** See [How Flow Behaves](../operations/behavior.md)
> **Looking for something specific?** [TLS and HTTP/2](../data-plane/tls-and-http2.md) • [Configuration Reference](README.md) • [Policies](../policies/README.md) • [Performance](../performance/README.md)

Flow picks exactly one route per request. This page covers the matchers you can write and
how Flow decides which route wins when several match. For a complete, runnable config, see
[`examples/rest-api-gateway.kdl`](../examples/rest-api-gateway.kdl) in [Examples](../getting-started/examples.md).

## The `match` block

Every route has a `name` (unique within its service) and a `match` block containing one matcher.

```kdl
route {
    name "api"
    match {
        path-prefix "/api"
    }
    ...
}
```

## Matchers

Paths are matched in their normalized form (see `path-prefix`). The backend still receives the path as the client sent it,
unless you rewrite it with [URI transform](../policies/uri-transform.md).

### `path-prefix`

Matches when the request path is exactly the prefix, or continues past it at a `/` boundary.

```kdl
match {
    path-prefix "/api/v2"
}
```

Matches `/api/v2`, `/api/v2/` and `/api/v2/users`. Does **not** match `/api/v21` or
`/api/v2x`: the prefix has to end at a path segment, so `/health` never captures
`/healthz`. Use `path-regex` if you need to match across that boundary.

| Route prefix | Request path | Result |
|---|---|---|
| `/api/v2` | `/api/v2` | Match |
| `/api/v2` | `/api/v2/` | Match |
| `/api/v2` | `/api/v2/users` | Match |
| `/api/v2` | `//api//v2//users` | Match (repeated slashes are collapsed first) |
| `/api/v2` | `/api/v21` | Not matched (the prefix must end at a `/`) |
| `/api/v2` | `/api/v2x` | Not matched |
| `/api/v2` | `/api` | Not matched (shorter than the prefix) |
| `/api/v2` | `/other` | Not matched |
| `/api` | `/api` | Match |
| `/api` | `/api/` | Match |
| `/api` | `/api/users` | Match |
| `/api` | `/apix` | Not matched |
| `/api` | `/apix/users` | Not matched |
| `/health` | `/health` | Match |
| `/health` | `/healthz` | Not matched |
| `/` | `/` | Match |
| `/` | `/index.html` | Match |
| `/` | `/x/y` | Match |

Prefixes written with a trailing slash are corrected when the config loads:

| Prefix in the config | Prefix Flow uses | Warning logged |
|---|---|---|
| `/api` | `/api` | No |
| `/api/` | `/api` | Yes |
| `/api/v1/` | `/api/v1` | Yes |
| `/` | `/` | No |
| `//` | `/` | Yes |

Two more rules:

- **`path-prefix "/"` matches every path.** It is the catch-all route. Because a longer prefix
  scores higher, any more specific route still wins, and `"/"` only receives requests that no
  other route matched.
- **Write prefixes without a trailing slash.** Flow normalizes the request path before matching
  (it decodes percent-encoded characters, collapses repeated slashes, resolves `.` and `..` segments and drops
  a trailing slash), so
  a prefix ending in `/` could never match. Flow removes the trailing slash when it loads the
  config (`"/api/"` is used as `"/api"`) and logs a warning with the config line; remove the
  slash from the config to silence it.

### `path-regex`

Matches when a regular expression finds a match anywhere in the path. Use `^` and `$` to match the whole path.

```kdl
match {
    path-regex "^/static/.*\\.(js|css|png|svg)$"
}
```

### `header`

Matches when a regular expression finds a match in the value of the named request header. If the header is sent more than once, only the first value is used.

```kdl
match {
    header name="X-Tenant" value-regex="^acme-.*$"
}
```

Useful for multi-tenant routing and API versioning.

### `sni`

Exact match on the TLS SNI (or, without TLS, the `Host` header, or `:authority` for an HTTP/2 client that sends no `Host`), with the port stripped.

```kdl
match {
    sni "payments.example.com"
}
```

### `sni-suffix`

Matches every host that ends with the suffix. The suffix must start with a dot.

```kdl
match {
    sni-suffix ".internal.example.com"
}
```

Matches `payments.internal.example.com`, `auth.internal.example.com`, and so on.

SNI matching supports exact and suffix patterns only; there is no regex form. For anything more complex, match on the `Host` header with the `header` matcher, split the patterns across routes, or run separate Flow instances for different SNI groups.

### Implicit AND — multiple matchers in one `match` block

When a `match` block contains more than one matcher node directly (without `all` or `any`),
Flow treats them as an implicit AND — every matcher must match.

```kdl
match {
    path-prefix "/secure/data"
    header name="Authorization" value-regex="^Bearer .+$"
}
```

This is shorthand for the explicit `all {}` form below. Both behave identically.

### `all` — logical AND

Every sub-matcher must match. Scores are **summed**.

```kdl
match {
    all {
        path-prefix "/secure/data"
        header name="Authorization" value-regex="^Bearer .+$"
    }
}
```

A request must have *both* the path prefix and a bearer token. Missing either means no
match.

An `all` block, or a `match` block with several matchers, can hold each kind of matcher once: two `header`
matchers in one block are refused when the config loads. `all` and `any` cannot be nested inside each other.

### `any` — logical OR

The highest-scoring sub-matcher wins. Score is the **max** of the components.

```kdl
match {
    any {
        path-prefix "/health"
        path-prefix "/ping"
    }
}
```

---

## How ties are broken: scoring

When multiple routes match a request, Flow computes a **score** for each and picks the
highest. The rules:

| Matcher | Score |
|---|---|
| `sni` (exact host) | Higher than any path or header score: **always wins** |
| `sni-suffix` | Length of the suffix |
| `path-prefix` | Length of the prefix — **longer prefix wins** |
| `path-regex` | Byte length of the matched region |
| `header` | Fixed weight of **500** |
| `all` | **Sum** of its components |
| `any` | **Max** of its components |

When two routes have the same score, the one written later wins. Flow refuses to load two routes with the same
`match` block if they also share a method and a protocol.

Three consequences worth internalizing:

1. **A longer path prefix always beats a shorter one.** `/api/v2` (7) beats `/api` (4),
   which beats `/` (1). This is what makes layered routes work naturally.

2. **A header match outweighs most path matches.** Its fixed 500 is far above any realistic
   path length, so a route matching on a header takes precedence over one matching only on
   a path. To limit a header route to one part of your API, add a `path-prefix` to its
   `match` block.

3. **An exact SNI match beats everything.** Use it when a hostname must be routed
   unconditionally. Add a `path-prefix` to split one host into several routes: the longer prefix wins.

## Methods and protocols are filters, not matchers

`allowed-methods` and `allowed-protocols` are **not** part of scoring:

- **Method:** of the routes that match, Flow takes the highest-scoring one that allows the method. If none does, the
  answer is **405**, with an `Allow` header that lists the methods of all matching routes.
- **Protocol:** checked on the chosen route. If the request's protocol isn't listed, Flow answers **426**
  (it arrived over plain HTTP and the route lists `https` or `h2`) or **400**. It does not try another route.

## No match

If no route matches, Flow returns **502**.

---

## Trying it out

These examples assume a service with a plain HTTP listener on `:8080` and a TLS listener on
`:4443`. Every example is shown for both. `-k` tells curl to accept a self-signed
certificate.

### Path prefix

```bash
# HTTP
curl -v http://localhost:8080/anything/api/v2/users

# HTTPS
curl -kv https://localhost:4443/anything/api/v2/users
```

With routes on both `/anything/api` and `/anything/api/v2`, the **longer prefix wins** — the
`/v2` route handles this request.

```bash
# Falls to the shorter /anything/api route
curl -v http://localhost:8080/anything/api
curl -kv https://localhost:4443/anything/api
```

### Header

```bash
# Matches a route with header name="X-Tenant" value-regex="^acme-.*$"
curl -v http://localhost:8080/anything -H "X-Tenant: acme-test"
curl -kv https://localhost:4443/anything -H "X-Tenant: acme-test"

# No match — different tenant, falls through (502 if nothing else matches)
curl -v http://localhost:8080/anything -H "X-Tenant: globe-test"
```

### Header beats path

```bash
curl -v http://localhost:8080/anything/api/v2/users -H "X-Tenant: acme-test"
curl -kv https://localhost:4443/anything/api/v2/users -H "X-Tenant: acme-test"
```

Even though the path matches a `/anything/api/v2` route, the **header route wins** — its
fixed score of 500 outweighs the 15-character path prefix.

### AND (`all`)

```bash
# Matches: has both the path and the bearer token
curl -v http://localhost:8080/anything/secure/data -H "Authorization: Bearer eyJhbGciOi..."
curl -kv https://localhost:4443/anything/secure/data -H "Authorization: Bearer eyJhbGciOi..."

# No match: right path, missing header
curl -v http://localhost:8080/anything/secure/data
```

### OR (`any`)

```bash
curl -v http://localhost:8080/anything/health
curl -v http://localhost:8080/anything/ping
curl -kv https://localhost:4443/anything/health
```

Both paths hit the same route.

### Path regex

```bash
curl -v http://localhost:8080/anything/static/app.js
curl -v http://localhost:8080/anything/static/app.css
curl -kv https://localhost:4443/anything/static/app.png
```

### SNI and `Host`

On **HTTPS**, `sni` matches the TLS SNI. On **plain HTTP** there is no SNI, so `sni` matches
the **`Host` header** instead — which is why these work over HTTP:

```bash
# HTTP — the Host header stands in for SNI
curl -v http://localhost:8000/ -H "Host: onevariable.com"

# HTTPS — the SNI must actually match; a spoofed Host header will not help
curl -kv https://localhost:8443/ -H "Host: onevariable.com"
```

That second command **fails to match**: curl sends SNI `localhost` (from the URL) while the
`Host` header claims `onevariable.com`. On TLS, Flow matches the SNI, not the header.
Only a TLS client that sends no SNI, for example one that connects to an IP address, is matched on its `Host` header.

This match — and backend selection right after it — happens before any `upstream-request`
filter runs. If you rewrite `Host` with [`header-transform`](../policies/header-transform.md#rewriting-host-does-not-change-which-backend-was-picked),
that happens later and changes only what the backend receives, never which backend was
already picked.

### SNI suffix

```bash
curl -v http://localhost:8000/get -H "Host: payments.internal.example.com"
curl -v http://localhost:8000/get -H "Host: auth.internal.example.com"
```

Both match a route with `sni-suffix ".internal.example.com"`.

### Methods

```bash
# Matches a route with allowed-methods "GET"
curl -v -X GET http://localhost:8080/anything/test

# 405 Method Not Allowed, if no other matching route allows POST
curl -v -X POST http://localhost:8080/anything/test

# 501 Not Implemented: not a standard method
curl -v -X PURGE http://localhost:8080/anything/test
```

In the config, method names are case-insensitive. Flow accepts the nine standard methods: `GET`, `POST`, `PUT`, `DELETE`,
`PATCH`, `HEAD`, `OPTIONS`, `CONNECT` and `TRACE`. It refuses to load a config that lists any other. `CONNECT` requests always get `405`.

### Protocols

This is the one that surprises people. Given a route with:

```kdl
allowed-protocols "https" "h2"
```

then:

```bash
# Works — TLS
curl -kv https://localhost:4443/anything/test

# 426 Upgrade Required — the route requires TLS, this is plain HTTP
curl -v http://localhost:8080/anything/test
```

A protocol mismatch is **not** a routing miss. The route matched; the request was then
rejected. You get **426** (TLS required) or **400** (wrong HTTP version) — not a 502. Add
`"h1"` (plain HTTP/1.1) and, if needed, `"http"` (other plain HTTP) to `allowed-protocols` if the route should accept plain HTTP.

---

## Performance note

Flow classifies your routes at startup and picks a caching strategy automatically:

| Routes in the service | Strategy |
|---|---|
| Path prefixes, also combined with `header`, `sni`, `all` or `any` | A prefix index and a cache: the fastest |
| At least one `path-regex` | A two-level cache, best for paths that repeat |
| No path matcher at all, only `header`, `sni` or `sni-suffix` | Every route is checked on every request |

You don't configure this. If a service is latency-critical and has many routes, prefer path prefixes.

The dynamic cache size is tunable per service with `route-cache-dynamic-capacity`.
