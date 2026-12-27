# FAQ

Short answers to frequently asked questions, with a link to the page that has the detail. For what is available and what is planned, see the [Roadmap](../roadmap.md).

Questions run top-down from product and positioning to the technical detail: what Flow is and where it fits, then what traffic it carries, the policies it applies, its performance, and finally how it is deployed and operated.

## Scope and roadmap

**Is Flow a service mesh, a load balancer, or a WAF?** 
Flow sits alongside them; see [Where Flow Fits](../evaluate/README.md).

The discovery and governance surfaces below each ship on their own timeline, so they are listed separately. For the current status of all of them, see [Discovery & governance](../ai-gateway/discovery/README.md).

**Does Flow have an MCP server registry?** 
Not yet — the [MCP registry](../ai-gateway/discovery/mcp-registry.md), where teams register MCP servers for discovery and governance, is on the [Roadmap](../roadmap.md#gateways). Flow carries MCP traffic today; the registry builds on top of it.

**Does Flow have an agent registry?** 
Not yet — the [Agent registry](../ai-gateway/discovery/agent-registry.md), where teams register their agents for discovery and governance, is on the [Roadmap](../roadmap.md#gateways). Flow carries agent (A2A) traffic today; the registry builds on top of it.

**Does Flow have a skills registry?** 
Not yet — the [Skills registry](../ai-gateway/discovery/skills-registry.md), for discovering and governing the skills available across your platform, is on the [Roadmap](../roadmap.md#gateways).

**Does Flow have a model catalogue?** 
Not yet — the [Model catalogue](../ai-gateway/discovery/model-catalogue.md), the organization's central list of purchased models with per-team access control and usage records, is on the [Roadmap](../roadmap.md#gateways). Flow routes to the model providers you configure today; the catalogue builds on top of it.

## Traffic and protocols

**Can Flow proxy gRPC?** 
Yes. gRPC over cleartext HTTP/2 or TLS, on either hop between the client, Flow and the backend, including streaming calls, is proxied end to end. See [gRPC](../data-plane/grpc.md).

**Can Flow do virtual hosting?** 
Yes, by TLS SNI or by header matching. See [Routing](../configuration/routing.md).

**Can Flow sit in front of an LLM provider?** 
Yes, for the traffic today. LLM provider APIs are HTTPS with Server-Sent Events for streaming — protocols Flow already handles — so Flow routes, secures and rate-limits that traffic now; it is the foundation the LLM gateway builds on. The AI-aware control layer (token and spend budgets, model routing, provider failover, AI caching, guardrails) is on the [Roadmap](../roadmap.md#gateways). See [LLM gateway](../ai-gateway/llm.md).

**Can Flow proxy MCP traffic?** 
Yes. MCP is JSON-RPC over HTTP (Streamable HTTP with SSE) — Flow carries it today with routing, security and rate limiting as the foundation; tool-level access control and MCP-aware guardrails are on the [Roadmap](../roadmap.md#gateways). See [MCP gateway](../ai-gateway/mcp.md).

**Can Flow handle agent-to-agent (A2A) traffic?** 
Yes. A2A is HTTP with JSON-RPC and SSE — Flow carries it today with routing, security and rate limiting as the foundation; agent-aware control such as iteration budgets and task correlation is on the [Roadmap](../roadmap.md#gateways). See [Agent gateway](../ai-gateway/agents.md).

## Policies and traffic control

**Can Flow cache responses?** 
Yes. cache-response policy does that. It is TTL-based, held in memory, `Cache-Control` aware, and supports Vary-based variants and per-identity isolation. See [Cache response](../policies/cache-response.md).

**Can Flow redirect HTTP to HTTPS, or move an API to a new address?** 
Yes. The `redirect` policy can do that. It answers with a `3xx` and a `Location` and never calls the backend. For http to https, run a small service on the plain port that redirects everything. See [Redirect](../policies/redirect.md).

**Can Flow handle CORS for browser applications?** 
Yes. Add a `cors` policy to a service or route and Flow answers preflight requests itself and adds the `Access-Control-*` headers. See [CORS](../policies/cors.md).

**Can Flow limit the size of uploads?** 
Yes. Add the `request-size-limit` policy to a route and requests with a larger body get `413`. See [Request size limit](../policies/request-size-limit.md).

**Can Flow limit the size of responses?** 
Yes. Add the `response-size-limit` policy to the `upstream-response` block: a response whose declared length is over the limit gets a `502`, and one that grows past it while streaming is cut off. See [Response size limit](../policies/response-size-limit.md).

**Can Flow check whether a backend is healthy?** 
Yes. Set `health-check "Active"` in the `load-balance` block and Flow probes each backend and removes unhealthy ones from the pool. See [Health checking](../policies/health-checking.md).

**Do rate limits apply across several Flow instances?** 
No. Each instance keeps its own in-memory limits, so a client's effective limit is the configured limit multiplied by the number of instances behind your load balancer. See [How Flow Behaves](../operations/behavior.md#multiple-instances) for how to size for that, and the [Roadmap](../roadmap.md#traffic-control) for status.

## Performance

**What throughput can I expect?** 
It depends on CPU cores, protocol, encryption, payload size, number of policies and other factors based on usecase: roughly 14,900 to 32,000 requests per second on 2 vCPUs is what has been benchmarked. For details See [Performance](../performance/README.md).

## Deployment and operations

**Can Flow run in Kubernetes?** 
Yes. Deploy it as a DaemonSet or a Deployment and expose it with a Service. Upstream connectors accept Kubernetes DNS names such as `orders-svc.default.svc.cluster.local:8080` and refresh the backend pool when the address changes. Discovery is DNS-based, not watch-based. See [DNS Resolution](../configuration/dns.md).

**Does Flow need a license?** 
Yes. Every instance needs a valid license file, checked at startup and while Flow runs. See [Licensing](../operations/license.md) and [How Flow Behaves](../operations/behavior.md#license-check).

**How do I see what Flow is doing?** 
Flow exposes a Prometheus [metrics endpoint](../operations/metrics.md), can add [timing headers](../policies/timing-header.md) to responses, and writes application logs. See [Operations](../operations/README.md#logging).

**Can I see all my Flow instances in one place?** 
Yes. Connect them to the control plane, which shows which ones are running and how many requests they serve. See [Control plane](../control-plane/README.md).

**Does Flow keep working if the control plane is down?** 
Yes. Requests never pass through the control plane, and Flow connects again by itself. See [How it connects](../control-plane/README.md#how-it-connects).
