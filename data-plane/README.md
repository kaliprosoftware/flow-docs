# Data plane

The data plane is Flow itself, the `flow` program. It runs in front of your services and handles your traffic. This page helps you find what you need to set it up and run it.

> **New here?** Start with [Getting Started](../getting-started/README.md).
> **Several Flow instances?** The [control plane](../control-plane/README.md) shows them in one place.

## Guides

Step by step, with a complete configuration to copy and a way to see it work:

- **[Handle backend failures](handle-backend-failures.md):** keep an API available when a backend goes down
- **[Secure an API](secure-an-api.md):** HTTPS, and only requests with a valid token
- **[Limit traffic](limit-traffic.md):** a limit on requests per client and on upload size
- **[Limit by customer plan](limit-by-plan.md):** a different limit for each plan, read from the token
- **[TLS and HTTP/2](tls-and-http2.md):** for your clients, and separately for your backend
- **[gRPC](grpc.md):** put Flow in front of a gRPC service
- **[Streaming and WebSocket](streaming-and-websocket.md):** connections that stay open

## Find a feature

| I want to | Read |
|---|---|
| Know which kinds of traffic Flow carries | [What Flow carries](what-flow-carries.md) |
| Send requests to the right backend | [Routing](../configuration/routing.md) |
| Control who can call my API | [Token authentication](../policies/token-auth.md) · [IP restriction](../policies/ip-restriction.md) · [CORS](../policies/cors.md) |
| Limit traffic | [Rate limiting](../policies/rate-limiting.md) · [Request size](../policies/request-size-limit.md) · [Response size](../policies/response-size-limit.md) |
| Keep serving when a backend fails | [Health checking](../policies/health-checking.md) · [Circuit breaker](../policies/circuit-breaker.md) |
| Set up TLS and HTTP/2 | [TLS and HTTP/2](tls-and-http2.md) |
| Carry gRPC, streaming or WebSocket | [gRPC](grpc.md) · [Streaming and WebSocket](streaming-and-websocket.md) |
| Choose protocols, load balancing and policies | [Choose your setup](choose-your-setup.md) |
| Start from a complete configuration | [Examples](../getting-started/examples.md) |

## See all your data planes

When you run several Flow instances, the [control plane](../control-plane/README.md) shows them in one place. To set it up, see [Connect a data plane](../control-plane/connect-a-data-plane.md).

> **Preview:** The control plane. See [Roadmap](../roadmap.md#control-plane).

The Data planes page lists every data plane and its [state](../control-plane/README.md#states-of-a-data-plane):

<p align="center"><img src="../images/control-plane-data-planes.png" alt="The Data planes page of the Flow control plane, with sample data: each data plane with its state, hostname, group, version, how long it has been running and when it was last seen" width="900" /></p>

The [Request counts](../control-plane/request-counts.md) page shows how many requests they serve:

<p align="center"><img src="../images/control-plane-request-counts.png" alt="The Request counts page of the Flow control plane, with sample data: the total for the last 7 days, the six kinds of requests, and a chart per day" width="900" /></p>

## Reference

| Page | Covers |
|---|---|
| [Configuration](../configuration/README.md) | Every block and setting of the configuration file |
| [Policies](../policies/README.md) | Every policy, by purpose, and where each one goes |
| [Command line](../configuration/cli.md) | Every option of the `flow` program |
| [Metric list](../operations/metrics-reference.md) | Every metric and label |

## Operate

| I want to | Read |
|---|---|
| Start and stop Flow | [Operations](../operations/README.md) |
| Upgrade without dropping connections | [Zero-downtime upgrades](../operations/upgrades.md) |
| Read the logs | [Logging](../operations/logging.md) |
| Monitor it | [Metrics](../operations/metrics.md) · [Queries](../operations/metrics-queries.md) |
| Know what Flow does when something goes wrong | [How Flow Behaves](../operations/behavior.md) |
| Plan capacity and tune it | [Sizing and capacity](../operations/sizing.md) · [Tuning](../performance/tuning.md) |
| Solve a problem | [Troubleshooting](../operations/troubleshooting.md) |
| Install or renew a license | [Licensing](../operations/license.md) |
