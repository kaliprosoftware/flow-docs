# Operations

> **New here?** Start with [Getting Started](../getting-started/README.md) or [Technical Overview](../getting-started/technical-overview.md)
> **Making a decision?** See [Choose your setup](../data-plane/choose-your-setup.md)
> **Know what to expect?** See [How Flow Behaves](behavior.md)
> **Looking for something specific?** [TLS and HTTP/2](../data-plane/tls-and-http2.md) • [Configuration Reference](../configuration/README.md) • [Routing](../configuration/routing.md) • [Performance](../performance/README.md)

Running Flow in production. This page covers starting and stopping.

| I want to | Read |
|---|---|
| Upgrade without dropping connections | [Zero-downtime upgrades](upgrades.md) |
| Decide how large a machine Flow needs | [Sizing and capacity](sizing.md) |
| Know what Flow writes, and where | [Logging](logging.md) |
| Monitor Flow with Prometheus | [Metrics](metrics.md) |
| Solve a problem, by status code | [Troubleshooting](troubleshooting.md) |
| Know what Flow does when something fails | [How Flow Behaves](behavior.md) |
| Install or renew a license | [Licensing](license.md) |

## Running

```bash
flow --config-kdl /etc/flow/config.kdl --license-file /etc/flow/license.json
```

Flow refuses to start without a valid, unexpired license file. It is checked after the
configuration is read and before any listener opens. See [Licensing](license.md) for where Flow looks for it
(`--license-file`, the `FLOW_LICENSE_FILE` env var, or a default path) and what happens as it
approaches expiration. In a container/orchestrator, `FLOW_LICENSE_FILE` set once in the
deployment spec is usually more convenient than repeating the flag.

Validate the config first — in CI, and again before any deploy:

```bash
flow --config-kdl /etc/flow/config.kdl --validate-configs
```

This parses the file, builds every route and connector, and exits without binding ports. It
also checks the license (that check has no network dependency, so it isn't skipped here the
way some other startup checks are).

## Running in the background

```kdl
system {
    daemonize true
    pid-file "/var/run/flow.pid"
}
```

`pid-file` is **required** when `daemonize` is true, and must be an absolute path.

If you're running under systemd, Docker, or another supervisor, leave `daemonize false` and
let the supervisor manage the process — that's the usual choice.

**Also redirect logs to a file when you daemonize.** `daemonize` detaches the *process*, but
logs still go to stdout by default, which has nowhere useful to go once nothing is reading it —
set `output "file"` so logs actually land somewhere:

<!-- check-docs: skip -->
```kdl
system {
    daemonize true
    pid-file "/var/run/flow.pid"

    logging {
        app-log {
            output "file"
            log-dir "/var/log/flow"
        }
    }
}
```

Flow writes to `<log-dir>/flow-application.log`. See [Configuration](../configuration/system.md#loggingapp-log)
for the full `logging.app-log` reference.

---

## Stopping Flow

Flow reacts to three signals:

| Signal | Behavior |
|---|---|
| `SIGTERM` | Graceful stop. Flow stops accepting new connections immediately, then waits for the **shutdown timeout** (25 seconds by default) so running requests can finish, then exits. It waits the whole time even if no requests are in flight. |
| `SIGINT` (Ctrl-C) | Fast stop. Flow exits without draining. |
| `SIGQUIT` | Hands the listening sockets to a new process during an [upgrade](upgrades.md). |

Set the timeout in the [`system` block](../configuration/system.md):

```kdl
system {
    shutdown-timeout-secs 25
}
```

Requests and streams (SSE, WebSocket, gRPC) still running when the time is up are cut.

### Stop limits by platform

Most platforms send `SIGTERM`, wait, and then force the process to stop with `SIGKILL`. Flow can take up to 5 seconds to exit after its shutdown timeout, so set the platform's limit at least 5 seconds above `shutdown-timeout-secs`. For the default of 25, that is 30 seconds. A Flow that reports to a [control plane](../control-plane/README.md) can take 2 seconds more, to send its last request counts.

| Platform | Default limit | Fits Flow's default | Where to change it |
|---|---|---|---|
| Kubernetes | 30 seconds | Yes | `terminationGracePeriodSeconds` in the pod spec. Time spent in a `preStop` hook counts towards it. |
| Docker | 10 seconds | No | `--stop-timeout 30` on `docker run`, or `--timeout 30` on `docker stop` |
| Docker Compose | 10 seconds | No | `stop_grace_period: 30s` on the service |
| Amazon ECS | 30 seconds | Yes | `stopTimeout` in the container definition, up to 120 on Fargate |
| systemd | 90 seconds, or less on some distributions | Yes | `TimeoutStopSec=` in the `[Service]` section |

If you cannot raise the limit, lower `shutdown-timeout-secs` instead: `5` fits Docker's default.

> **Planned:** exiting as soon as connections drain. See [Roadmap](../roadmap.md#operations).

---

## Logging

Flow logs to stdout by default. Set the level with `--log-level` or
`system.logging.app-log.level`:

```bash
flow --config-kdl config.kdl --log-level info
```

Flow has two logs — the application log (Flow's own startup, configuration faults and runtime
faults) and per-request records (opt-in, via the [`file-log`](../policies/file-log.md) policy).
There is no per-request record by default.

See [Logging](logging.md) for what each carries, what each level means, how to write the
application log to a file, and what happens when a backend fails. Redirecting to a file is
worth doing if you are also using `daemonize` (see [above](#running-in-the-background)).

---

## Detecting failing backends

Turn on [active health checking](../policies/health-checking.md), and alert when Flow starts returning 502s. [Metrics queries](metrics-queries.md) shows how to tell errors from your backend and from Flow apart, and [How Flow Behaves](behavior.md#upstream-failures) what clients receive.
