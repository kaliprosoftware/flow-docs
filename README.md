<p align="center"><img src="images/Flow_light_background_logo.png" alt="Flow Unified Gateway" width="500" height="200"></p>
<h2 align="center">Flow Unified Gateway</h2>
<h3 align="center"> <br> AI (LLM · MCP · Agent) Gateway & API Gateway<br>With Registry for Skills & Agents<br> And Model Catalogue </h3>
<p align="center"><img src="images/Flow_Animation-1.webp" alt="Animation: streams of traffic flow into the Flow Unified Gateway and out again" width="600"></p>
<h3>Purpose-built to be hyper-fast, secure and extremely lightweight</h3>


One fast, secure, lightweight gateway instead of a different product per protocol. It sits in front of your services and takes care of routing, security and resilience, so your applications don't have to.

**Flow is an API gateway today, and it already carries LLM, MCP and agent traffic.**

> **Pre-release software.** Flow is under active development, so configuration and behavior may change between builds. Once Flow reaches a stable release, changes that break existing configurations will be called out explicitly.

## Why Flow
<p align="center"><img src="images/Flow_benefits.jpg" alt="Flow Unified Gateway Benefits" /></p>

- **Spend less on infrastructure:** about 9–10× less memory on average than the gateways we compared, at about 20–60 MB.
- **Stays out of your latency budget:** about 5–10 µs added at the median, depending on protocol.
- **High throughput on small machines:** 14,900 to 32,000 requests a second on 2 vCPUs, depending on protocol and encryption.
- **Encrypt without giving up speed:** 24,500 requests a second with HTTP/2 over TLS on both sides.
- **Simple to run:** one configuration file, and no coordination between instances.

Measured results and method: [Performance](performance/README.md) · [Comparisons](evaluate/comparisons/README.md)

## What Flow does

- **Traffic management:** routing and load balancing across services, for REST, gRPC, streaming and WebSocket traffic
- **Security:** authentication, access control and encrypted connections
- **Resilience:** health monitoring and traffic protection that keep your services available when something fails or demand surges
- **Performance:** caching and efficient handling of modern and streaming protocols
- **Observability:** metrics, logs and timing data that show what is happening and where the time goes
- **Operations:** one configuration file, and upgrades without downtime

<p align="center"><img src="images/Flow_Diagram.png" alt="Flow Unified Gateway Overview" /></p>

## Data plane and control plane

- **[Data plane](data-plane/README.md):** Flow itself. It runs in front of your services and handles your traffic.
- **[Control plane](control-plane/README.md):** an optional, separate program that shows all your Flow instances in one place. Your traffic never passes through it.

> **Preview:** the control plane. See [Roadmap](roadmap.md#control-plane).

<p align="center"><img src="images/control-plane-home.png" alt="The Home page of the Flow control plane, with sample data: how many data planes are connected, lost and stopped, the state of each data plane group, and the Flow versions in use" width="900" /></p>

## Quick start

### 1. Run a data plane

This is Flow itself, and all you need to handle traffic.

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

### 2. Add a control plane (optional)

See all your Flow instances and their request counts in one place. **[Connect a data plane](control-plane/connect-a-data-plane.md)** is the quick start: it starts a control plane on your computer and connects a Flow to it, in four steps.

## Where Flow is going

Flow is growing into a gateway for LLMs, MCP servers and AI agents. [AI gateway](ai-gateway/README.md) shows what works today, and the [Roadmap](roadmap.md#gateways) what is planned.

## Documentation

**Get started**

[Getting Started](getting-started/README.md) · [Technical Overview](getting-started/technical-overview.md) · [Examples](getting-started/examples.md) · [FAQ](getting-started/faq.md)

**By product**

| | Guides | Reference | Operate |
|---|---|---|---|
| **[Data plane](data-plane/README.md)** | [Choose your setup](data-plane/choose-your-setup.md) · [Secure an API](data-plane/secure-an-api.md) · [Limit traffic](data-plane/limit-traffic.md) · [Handle backend failures](data-plane/handle-backend-failures.md) | [Configuration](configuration/README.md) · [Policies](policies/README.md) · [Command line](configuration/cli.md) · [Metric list](operations/metrics-reference.md) | [Run](operations/README.md) · [Upgrade](operations/upgrades.md) · [Monitor](operations/metrics.md) · [Logging](operations/logging.md) · [How Flow Behaves](operations/behavior.md) · [Licensing](operations/license.md) |
| **[Control plane](control-plane/README.md)** | [Connect a data plane](control-plane/connect-a-data-plane.md) · [Replace a group key](control-plane/replace-a-group-key.md) · [Check a configuration](control-plane/check-a-configuration.md) | [Configuration](control-plane/configuration.md) · [Request counts](control-plane/request-counts.md) · [API](control-plane/api.md) | [States](control-plane/README.md#states-of-a-data-plane) · [Connection problems](control-plane/README.md#if-a-data-plane-does-not-connect) |
| **[AI gateway](ai-gateway/README.md)** | [LLM provider](ai-gateway/put-flow-in-front-of-an-llm.md) · [MCP server](ai-gateway/put-flow-in-front-of-an-mcp-server.md) · [Agent](ai-gateway/put-flow-in-front-of-an-agent.md) | Same as the data plane | Same as the data plane |

**About Flow**

[Where Flow Fits](evaluate/README.md) · [Performance](performance/README.md) · [Comparisons](evaluate/comparisons/README.md) · [Roadmap](roadmap.md) · [Changelog](changelog.md)
