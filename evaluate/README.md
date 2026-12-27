# Where Flow Fits

> **See also:** [Technical Overview](../getting-started/technical-overview.md) • [How Flow Behaves](../operations/behavior.md) • [Roadmap](../roadmap.md) • [FAQ](../getting-started/faq.md)

Flow is one gateway for your API and AI traffic. It runs on your own servers, between your clients and your backends, and does the work that every service would otherwise do for itself: encryption, authentication, limits, routing and handling failures.

This page helps you decide whether it suits what you are building.

## What you can use it for

| You want to | What Flow does | Read |
|---|---|---|
| Put many services behind one address | Sends each request to the right backend by path, header or hostname | [Routing](../configuration/routing.md) |
| Let in only the right clients | Checks a token before the request reaches a backend, and allows or blocks IP ranges | [Secure an API](../data-plane/secure-an-api.md) |
| Protect backends from too much traffic | Limits requests per client, IP, path or token claim, and the size of requests and responses | [Limit traffic](../data-plane/limit-traffic.md) |
| Stay available when a backend fails | Checks backends, stops sending traffic to one that fails, and uses the others | [Handle backend failures](../data-plane/handle-backend-failures.md) |
| Carry more than REST | Handles gRPC, Server-Sent Events and WebSocket on the same gateway, with the same configuration file | [What Flow carries](../data-plane/what-flow-carries.md) |
| Control calls to LLM providers, MCP servers and agents | Lets in only your applications, and limits requests for each application or MCP tool | [AI gateway](../ai-gateway/README.md) |
| Answer repeated requests faster | Keeps responses in memory and answers from there | [Response caching](../policies/cache-response.md) |
| See what is happening | Provides metrics, access logs and timing for each route | [Metrics](../operations/metrics.md) |

## Why Flow

- **Small:** it needs little memory and CPU, so it runs on small machines. See [Performance](../performance/README.md).
- **Fast:** it adds microseconds to a request, not milliseconds. See [the latency Flow adds](../performance/README.md#the-latency-flow-adds).
- **HTTP/2 all the way:** to your clients and to your backends, with or without TLS. See [TLS and HTTP/2](../data-plane/tls-and-http2.md).
- **Simple to run:** one program and one configuration file, with no database.
- **Independent instances:** each one works by itself. To grow, start another with the same file.
- **Yours:** it runs where you decide, and your traffic goes only to the backends you configure.

For measurements next to other gateways, see [Comparisons](comparisons/README.md).

## Where it runs

```
Clients: web, mobile, partners, AI applications
  |
  v
[Flow]  TLS, routing, authentication, limits, caching, metrics
  |
  +--> Your services: REST, gRPC, WebSocket
  +--> LLM providers
  +--> MCP servers and agents
```

Flow runs on a virtual machine, on your own hardware, or in a container, with or without Kubernetes. See [supported operating systems](../getting-started/README.md#supported-operating-systems). With several instances, put a load balancer in front of them. The [control plane](../control-plane/README.md) can show them all in one place.

## Fits in with what you have

| You already run | Where Flow goes | What Flow adds |
|---|---|---|
| A load balancer | Behind it, as one or several instances | Routing by path and header, authentication, limits and caching |
| A web application firewall (WAF) | Behind it | Token checks, IP rules and limits for each client |
| A CDN | Behind it | Caching of API responses close to your services, and control over every API call |
| A service mesh | In front of it, as the entrance | One place for authentication, limits and routing of traffic from outside |
| Kubernetes | In front of your services, reached by their DNS names | The same gateway and configuration file as outside Kubernetes |

## Next steps

- **Try it:** the [quick start](../README.md#quick-start) sends a first request through Flow
- **Plan your setup:** [Choose your setup](../data-plane/choose-your-setup.md) compares protocols, load balancing and policies
- **Check a feature:** the [Roadmap](../roadmap.md) says what is available and what is planned
- **Know what to expect:** [How Flow Behaves](../operations/behavior.md) describes errors, limits and restarts
