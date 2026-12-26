<p align="center"><img src="images/Flow_light_background_logo.png" alt="Flow Unified Gateway" width="500" height="200"></p>
<h2 align="center">Flow Unified Gateway</h2>
<h3 align="center"> <br> AI (LLM · MCP · Agent) Gateway & API Gateway<br>With Registry for Skills & Agents<br> And Model Catalogue </h3>
<p align="center"><img src="images/Flow_benefits.jpg" alt="Flow Unified Gateway Benefits" /></p>
<h3>Purpose-built to be hyper-fast, secure and extremely lightweight</h3>


One fast, secure, lightweight gateway instead of a different product per protocol. It sits in front of your services and takes care of routing, security and resilience, so your applications don't have to.

**Flow is an API gateway today, and it already carries LLM, MCP and agent traffic.**

> **Pre-release software.** Flow is under active development, so configuration and behavior may change between builds. Once Flow reaches a stable release, changes that break existing configurations will be called out explicitly.

## Why Flow

- **Spend less on infrastructure:** about 9–10× less memory on average than the gateways we compared, at about 20–60 MB.
- **Stays out of your latency budget:** about 5–10 µs added at the median, depending on protocol.
- **High throughput on small machines:** 14,900 to 32,000 requests a second on 2 vCPUs, depending on protocol and encryption.
- **Encrypt without giving up speed:** 24,500 requests a second with HTTP/2 over TLS on both sides.
- **Simple to run:** one configuration file, and no coordination between instances.

Measured results and method: [Performance](performance/README.md) · [Comparisons](comparisons/README.md)

## What Flow does

- **Traffic management:** routing and load balancing across services, for REST, gRPC, streaming and WebSocket traffic
- **Security:** authentication, access control and encrypted connections
- **Resilience:** health monitoring and traffic protection that keep your services available when something fails or demand surges
- **Performance:** caching and efficient handling of modern and streaming protocols
- **Observability:** metrics, logs and timing data that show what is happening and where the time goes
- **Operations:** one configuration file, and upgrades without downtime

<p align="center"><img src="images/Flow_Diagram.png" alt="Flow Unified Gateway Overview" /></p>

## Data plane and control plane

- **Data plane:** Flow itself. It runs in front of your services and handles your traffic.
- **Control plane:** an optional, separate program that shows all your Flow instances in one place. Your traffic never passes through it.

> **Preview:** the control plane. See [Roadmap](roadmap.md#control-plane).

Read more: [Control plane](control-plane/README.md)

## Quick start

1. **Get Flow:** [download the archive](https://github.com/kaliprosoftware/flow-docs/releases/latest) for your platform and unpack it. Its README covers first-run setup.
2. **Get a license:** [request a trial license](https://flow.kaliprosoftware.com/trial-request.html).
3. **Get a config:** save [`examples/quickstart.kdl`](examples/quickstart.kdl), which routes everything to [httpbin.org](https://httpbin.org/anything).
4. **Start Flow:**

<p align="center"><img src="images/termcard-start.svg" alt="./flow --config-kdl examples/quickstart.kdl --license-file client_license.json" width="100%" /></p>

```zsh
./flow --config-kdl examples/quickstart.kdl --license-file client_license.json
```

Then send a request through it:

```bash
curl http://localhost:8080/anything
```

Next: [Getting Started](getting-started/README.md) walks through writing your own config, and [Licensing](operations/license.md) lists the other ways to pass the license file.

## Where Flow is going

> **Planned:** an AI-aware control layer and registries. See [Roadmap](roadmap.md#gateways).

| Area | Read more |
|---|---|
| LLM gateway | [LLM traffic and the gateway](llm/README.md) |
| MCP gateway | [MCP traffic and the gateway](mcp/README.md) |
| Agent gateway | [Agent traffic and the gateway](agents/README.md) |
| Model catalogue and the MCP, agent and skills registries | [Discovery and governance](discovery/README.md) |

## Documentation

| I want to | Read |
|---|---|
| Get it running | [Getting Started](getting-started/README.md) · [Examples](getting-started/examples.md) |
| Decide whether Flow fits | [Where Flow Fits](evaluate/README.md) · [Comparisons](comparisons/README.md) · [FAQ](getting-started/faq.md) |
| Configure it | [Configuration](configuration/README.md) · [Policies](policies/README.md) · [Traffic and APIs](traffic/README.md) |
| Run it in production | [Operations](operations/README.md) · [How Flow Behaves](operations/behavior.md) |
| See all my Flow instances in one place | [Control plane](control-plane/README.md) |
| Check speed and sizing | [Performance](performance/README.md) |
| See what's available and what changed | [Roadmap](roadmap.md) · [Changelog](changelog.md) |
