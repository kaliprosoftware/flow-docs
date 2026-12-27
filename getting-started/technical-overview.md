# Technical Overview

> **New here?** Start with [Getting Started](README.md)
> **Making a decision?** See [Choose your setup](../data-plane/choose-your-setup.md)
> **Know what to expect?** See [How Flow Behaves](../operations/behavior.md)
> **Looking for something specific?** [TLS and HTTP/2](../data-plane/tls-and-http2.md) • [Configuration Reference](../configuration/README.md) • [Routing](../configuration/routing.md) • [Performance](../performance/README.md)

## What is Flow?

Flow is a high-performance API and AI gateway written in Rust: an API gateway today, growing into a gateway for LLMs, MCP servers, and AI agents. Today, it terminates client connections, routes traffic based on HTTP paths, headers, or TLS SNI, verifies [tokens](../policies/token-auth.md) (JWT or opaque, via RFC 7662 introspection), and proxies requests to upstream backends with HTTP/1.1 and HTTP/2 support (with optional TLS) — all driven by a single KDL configuration file. Flow is growing into an LLM gateway with model management, an MCP gateway with an MCP server registry, an agent gateway with an agent registry, and a skills registry. See the [Roadmap](../roadmap.md) for what is available and what is planned.

## How It Works

Request flow through Flow:

```
Client
   |
   | (HTTP/1.1, HTTP/2, or h2c)
   | (with optional TLS)
   ↓
[Listener] ← accepts incoming connections
   |
   | (parsed request)
   ↓
[Router] ← matches request against all routes
   | (picks most specific match by path, header, SNI)
   ↓
[Route] ← contains the destination backend
   | (applies request-filters: rate limiting, IP blocking, etc.)
   ↓
[Upstream Selector] ← picks one backend (round-robin, random, hashing)
   |
   | (applies upstream-request modifiers: header rewriting, URI rewriting, etc.)
   ↓
[Backend] ← proxies request, receives response
   |
   | (applies upstream-response modifiers: header rewriting, timing, etc.)
   ↓
[Client] ← response sent back
   |
   | (response is complete — nothing below can change it)
   ↓
[Logging] ← records the request: metrics, and any logging filters (e.g. file-log)
```

## Core Concepts

### Services

A **service** is a single proxy instance that runs within Flow. Each service has its own listeners and routes. You can run multiple services in one Flow process, each handling a different set of clients or listening on different ports.

```kdl
services {
  MyGateway {
    listeners {
        "0.0.0.0:8080"
    }
    routes {
        /* routes here */
    }
  }
}
```

### Listeners

A **listener** is a port and protocol combination that accepts client connections.

```kdl
listeners {
  "0.0.0.0:80"          // HTTP on port 80
  "0.0.0.0:443" cert-path="./cert.pem" key-path="./key.pem" offer-h2=true  // HTTPS on port 443
  "/tmp/flow.sock"       // Unix domain socket
}
```

Listeners can be plaintext (HTTP) or encrypted (HTTPS/TLS).

### Routes

A **route** specifies how to match a request and where to send it.

```kdl
route {
  name "api"
  match {
      path-prefix "/api"
  }
  allowed-methods "GET" "POST"
  allowed-protocols "http" "h1" "h2"
  connectors {
    "10.0.0.1:80"
    "10.0.0.2:80"
  }
}
```

Every incoming request is matched against all routes. The most specific match wins. A route contains:
- **Matcher** — what requests it handles (path, header, SNI, etc.)
- **Connectors** — which backends to proxy to
- **Policies** — filters to apply (rate limiting, IP blocking, header rewriting)

### Connectors (Upstreams)

A **connector** is an upstream backend server. When a route matches, Flow picks one connector (backend) and proxies the request there.

```kdl
connectors {
  load-balance {
      selection "RoundRobin"
  }
  "10.0.0.1:80"
  "10.0.0.2:80"
}
```

Connectors can be HTTP/1.1, HTTP/2, or h2c, with optional TLS.

### Load Balancing

When a route has multiple connectors, Flow picks one using the **load balancing strategy**:

- **Round-robin**: Cycle through backends in order
- **Random**: Pick randomly
- **Consistent hashing**: Hash the path, or the client address and path, to keep routing to the same backend

```kdl
load-balance {
    selection "RoundRobin"
}
```

### Policies

**Policies** are filters that run before proxying, after proxying, or once the response is complete:

- **Rate limiting**: Limit how often each client, customer plan or path can call
- **IP blocking**: Block requests from CIDR ranges
- **Request header rewriting**: Add, remove, or modify headers
- **Response header rewriting**: Inject or strip response headers
- **Timing headers**: Add latency measurements for debugging
- **Access logging**: Write one record per request, after the response is sent

```kdl
path-control {
    request-filters {
        filter kind="ip-restriction" deny="192.168.0.0/16"
    }
    upstream-request {
        filter kind="header-transform" {
            upsert {
                header name="X-Api-Gateway" value="Flow"
            }
        }
    }
    upstream-response {
        filter kind="timing-header"
    }
}
logging {
    filter kind="file-log" destination="access"
}
```

`path-control` holds the three phases that can still affect the request or response; the separate `logging` block
runs after the response is complete and only observes. [Policies](../policies/README.md) covers all four attachment points
and which policy belongs in each.

## Request Lifecycle

Every request follows the same path:

1. **Accept** — Listener accepts connection from client (with optional TLS handshake)
2. **Parse** — Flow parses HTTP headers
3. **Route** — Find the most specific matching route
4. **Policy: Pre-upstream** — Apply request-phase policies (rate limiting, IP blocking)
5. **Select backend** — Choose one connector using the load balancing strategy
6. **Connect upstream** — Establish connection to backend (with optional TLS)
7. **Forward request** — Send request to backend, receive response
8. **Policy: Post-upstream** — Apply response-phase policies (header rewriting, timing)
9. **Respond to client** — Send response back to client
10. **Log** — Record the request now that the response is complete: metrics, and any [`logging` filters](../policies/README.md) such as [`file-log`](../policies/file-log.md)
11. **Close or reuse** — Close connection or keep alive for next request

All steps use the configuration from the matching route. If multiple steps require the same information (e.g., request headers), it's parsed once and reused.

Step 10 runs after the client already has the response, so nothing in it can change what was sent — a `logging` filter observes the request, it cannot alter or delay it. A request that never matched a route still reaches this step: it is recorded, and a service-level `logging` filter still runs for it (a route-level one cannot, since no route was selected).

## Key Design Choices

### Why Routing by Path, Header, and SNI?

These three dimensions cover the most common routing use cases:

- **Path** — Route to different services based on URL path (e.g., `/api/` → API service, `/static/` → CDN)
- **Header** — Route based on tenant ID, API key, or feature flag (multi-tenancy without separate ports)
- **SNI** — Virtual hosting at the TLS layer (e.g., `api.example.com` vs `admin.example.com` both on port 443)

Together, they handle 90% of routing needs without requiring request body inspection or other expensive operations.

### Why Terminate TLS at the Gateway?

- **Centralized certificate management** — One place to manage certificates and rotations
- **Offload crypto from backends** — Backends stay fast, don't do TLS handshakes
- **Visibility** — Can inspect headers (for routing) only after TLS termination
- **Flexibility** — Re-encrypt differently to each backend (TLS, h2c, etc.)

### Why h2c for Internal Networks?

On a trusted internal network, cleartext HTTP/2 (h2c) keeps many requests on one connection without the cost of TLS, and needs no certificates. See [TLS and HTTP/2](../data-plane/tls-and-http2.md#versions-of-http) for how it works, and [Performance](../performance/README.md#choosing-an-upstream-configuration) for when to use it.

## Next Steps

- **Getting started?** See [Getting Started](README.md) for your first Flow config
- **Choosing architecture?** See [Choose your setup](../data-plane/choose-your-setup.md) for protocol/load-balancing/policy guidance
- **Understanding protocols?** See [TLS and HTTP/2](../data-plane/tls-and-http2.md) for HTTP/1.1, HTTP/2, and h2c details
- **Understanding routing?** See [Routing](../configuration/routing.md) for matching rules and scoring
- **Configuration syntax?** See [Configuration Reference](../configuration/README.md) for complete KDL documentation
- **Available policies?** See [Policies](../policies/README.md) for all filter types
- **Performance and tuning?** See [Performance](../performance/README.md) for benchmarks and capacity planning
- **Production deployment?** See [Operations](../operations/README.md) for zero-downtime upgrades and sizing, and [Logging](../operations/logging.md) for what Flow writes
- **Know what to expect?** See [How Flow Behaves](../operations/behavior.md) for failure responses and known behaviors, and the [Roadmap](../roadmap.md) for what is planned
