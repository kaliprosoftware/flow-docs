<p align="center"><img src="images/Flow_light_background_logo.png" alt="Flow Unified Gateway" width="500" height="200"></p>
<h2 align="center">Flow Unified Gateway</h2>
<h3 align="center"> <br> AI (LLM · MCP · Agent) Gateway & API Gateway<br>With Registry for Skills & Agents<br> And Model Catalogue </h3>
<p align="center"><img src="images/Flow_Diagram.png" alt="Flow Unified Gateway Overview" /></p>
<h3>Purpose-built to be hyper-fast, secure and extremely lightweight</h3>


Flow is a Unified gateway for 
- API
- LLM
- MCP and 
- Agent traffic 

One fast, secure, lightweight gateway instead of a different products per protocol. It sits in front of your services doing all the good stuff so your applications don't have to for every interaction point. 

**Currently**
Flow is an API gateway that already carries LLM, MCP and agent traffic today. The AI-aware control layer (the LLM, MCP and agent gateways) and the MCP, agent and skills registries are on the [Roadmap](roadmap.md).
See the [Roadmap](roadmap.md) for more details.

> **Pre-release software.** Flow is under active development, so configuration and behavior may change between builds. Once it does, changes that break existing configurations will be called out explicitly.

## What Flow does

<details open>
<summary><b>API Gateway</b></summary>

- **Traffic management:** intelligent routing and load balancing across services
- **Security:** authentication, access control and encrypted connections
- **Resilience:** health monitoring and traffic protection that keep your services available when something fails or demand surges
- **Performance:** caching and efficient handling of modern and streaming protocols
- **Observability:** metrics and timing data that show what is happening and where the time goes
- **Operations:** straightforward configuration and upgrades without downtime

</details>

<details>
<summary><b>LLM Gateway</b> - foundations available today</summary>

**Today:** Flow carries LLM traffic now — HTTPS and SSE streaming to your providers, with routing, security, rate limiting and caching over it. See [LLM gateway](llm/README.md).

**Planned** (on the [Roadmap](roadmap.md#gateways)): token-aware rate limiting and spend limits, guardrails, model routing, provider failover and AI response caching.

</details>

<details>
<summary><b>MCP Gateway</b> - foundations available today</summary>

**Today:** Flow carries MCP traffic now — JSON-RPC over HTTP and SSE, with routing, security and rate limiting over it. See [MCP gateway](mcp/README.md).

**Planned** (on the [Roadmap](roadmap.md#gateways)): tool-level access control and rate limits, and MCP-aware guardrails.

</details>

<details>
<summary><b>Agent Gateway</b> - foundations available today</summary>

**Today:** Flow carries agent (A2A) traffic now — HTTP, JSON-RPC and SSE, with routing, security and rate limiting over it. See [Agent gateway](agents/README.md).

**Planned** (on the [Roadmap](roadmap.md#gateways)): iteration budgets and task correlation across agent delegations.

</details>

<details>
<summary><b>Model Catalogue</b> - on the roadmap</summary>

Your organization's central list of the models it has purchased, with control over who may use which and a record of how much each team and person has used. See [Model catalogue](discovery/model-catalogue.md) — planned, on the [Roadmap](roadmap.md#gateways).

</details>

<details>
<summary><b>MCP Server Registry</b> - on the roadmap</summary>

Where teams register their MCP servers for discovery and governance. See [MCP registry](discovery/mcp-registry.md) — planned, on the [Roadmap](roadmap.md#gateways).

</details>

<details>
<summary><b>Agent Registry</b> - on the roadmap</summary>

Where teams register their agents for discovery and governance. See [Agent registry](discovery/agent-registry.md) — planned, on the [Roadmap](roadmap.md#gateways).

</details>

<details>
<summary><b>Skills Registry</b> - on the roadmap</summary>

A registry for discovering and governing the skills available across your platform. See [Skills registry](discovery/skills-registry.md) — planned, on the [Roadmap](roadmap.md#gateways).

</details>

Flow already carries LLM, MCP and agent traffic today; the AI-aware control layer and the registries are planned. The [Roadmap](roadmap.md) lists what is available and what is planned.

## Get started

Getting working gateay in 4 simple steps.

1. Request a Flow Gateway license from <a href="[roadmap.md](https://tally.so/r/A7elXB)">here</a>
2. Create a Gateway config file by reading through [Getting Started](getting-started/README.md) guide.
> If you are in a rush to start, use a Quick Start from [`examples/quickstart.kdl`](examples/quickstart.kdl) - the simplest working config, routing everything to [httpbin.org](https://httpbin.org/anything). 

> More examples can be found at [Examples](getting-started/examples.md), including TLS, policies, gRPC and more.

3. Start Flow once you have both config and license file
<p align="center"><img src="images/termcard-start.svg" alt="flow --config-kdl gateway/config/quickstart.kdl --license-file client_license.json" width="100%" /></p>

```zsh
flow --config-kdl gateway/config/quickstart.kdl --license-file client_license.json
```

There are other options to pass the license file to flow with out passing the license each time. See [License](operations/license.md) for more details.

4. With flow running its time to Test the endpoint via Flow. Try command below in cmd
```
curl http://localhost:8080/anything
```

To know more about license precedence order check [License](operations/license.md)

## Documentation

### Frequently Asked Questions
Looking for a short answer to frequent questions? [FAQ](getting-started/faq.md)

### Decide - When Should I use Flow?
| Guide | What it covers |
|---|---|
| [Where Flow Fits](evaluate/README.md) | Is Flow the right tool? Where it sits alongside a service mesh, load balancer, WAF and cache |
| [Design Decisions](evaluate/design-decisions.md) | Which option should I choose? Protocol, load balancing, policies, routing patterns |
| [Comparisons](comparisons/README.md) | Measured against other gateways on identical hardware |
| [Flow Benchmark](performance/README.md) | Measured throughput, latency and memory - to judge whether Flow meets your numbers |

### Start here - If You want it running
| Guide | What it covers |
|---|---|
| [Getting started](getting-started/README.md) | Install, run and verify your first gateway |
| [Examples](getting-started/examples.md) | Complete, working KDL configs you can download and run as is |
| [Technical Overview](getting-started/technical-overview.md) | How does it work? Core concepts and the request lifecycle |

### Technical Stuff

Syntax:

| Guide | What it covers |
|---|---|
| [Configuration](configuration/README.md) | Full KDL reference: system, logging, services, listeners, connectors |
| [Command line](configuration/cli.md) | Every flag and how the CLI and config file interact |

What you can configure:

| Guide | What it covers |
|---|---|
| [Routing](configuration/routing.md) | Matching requests to routes and how ties are broken |
| [Policies](policies/README.md) | Every policy: what each does, its options and which phase it runs in |
| [Traffic & APIs](traffic/README.md) | What Flow carries: REST, GraphQL, JSON-RPC, gRPC, streaming, WebSocket, and AI/agent traffic |
| [REST APIs](traffic/rest.md) | The default HTTP/REST style and what applies to a REST route |
| [Non-REST APIs](traffic/non-rest.md) | WebSocket, gRPC, SSE, GraphQL, JSON-RPC |
| [AI & agent traffic](traffic/ai-and-agents.md) | LLM, MCP and A2A traffic carried today, and the AI-aware layer on the roadmap |
| [Transport](traffic/transport.md) | HTTP/1.1, HTTP/2, h2c and TLS: wire-level details and performance |
| [DNS Resolution](configuration/dns.md) | Hostname connectors, background refresh and what Flow does when DNS misbehaves |

AI & agent gateways:

| Guide | What it covers |
|---|---|
| [LLM gateway](llm/README.md) | LLM traffic carried today (HTTPS + SSE); the AI-aware control layer on the roadmap |
| [MCP gateway](mcp/README.md) | MCP traffic carried today (JSON-RPC / SSE); MCP-aware control on the roadmap |
| [Agent gateway](agents/README.md) | Agent (A2A) traffic carried today; agent-aware control on the roadmap |
| [Discovery & governance](discovery/README.md) | MCP, agent and skills registries and the model catalogue — all on the roadmap |

### Run it in production
| Guide | What it covers |
|---|---|
| [Operations](operations/README.md) | Running in production, zero-downtime upgrades, sizing |
| [Logging](operations/logging.md) | The application log and per-request records: what each carries, levels, destinations |
| [Metrics](operations/metrics.md) | The Prometheus endpoint: every metric, label and setting |
| [Benchmark](performance/README.md) | Safe operating rates, capacity planning and tuning |
| [How Flow Behaves](operations/behavior.md) | What to expect at runtime: failures, rate limiting across instances, connections, streaming, WebSocket, license check |
| [License](operations/license.md) | The license file, where Flow looks for it and what happens at expiration |

### What's happening or happened
| Guide | What it covers |
|---|---|
| [Roadmap](roadmap.md) | What is available and what is planned |
| [Changelog](changelog.md) | Release notes: what shipped and when, by version |
