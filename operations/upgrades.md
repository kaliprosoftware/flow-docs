# Zero-downtime upgrades

> **Operations:** [Running](README.md) • [Upgrades](upgrades.md) • [Sizing](sizing.md) • [Logging](logging.md) • [Metrics](metrics.md) • [Troubleshooting](troubleshooting.md)

Flow can hand its listening sockets to a new process without dropping a connection. In-flight
requests on the old process have the [shutdown timeout](README.md#stopping-flow) to finish while the new one starts serving immediately.

> Graceful upgrade uses file-descriptor passing over a Unix socket and is **Linux only**.

## Setup

```kdl
system {
    upgrade-socket "/tmp/flow-upgrade.sock"
}
```

The path must be absolute, and the same for the old and the new process. `upgrade` itself is **not** a config file setting — it must be passed on the CLI.

## The handoff

The upgrade is a three-step handshake. Missing the third step is the most common mistake.

```bash
# 1. The old instance is already running. Find its PID.
pgrep -f 'flow.*config.kdl'

# 2. Start the new instance with --upgrade.
#    It connects to the upgrade socket and waits for the sockets to be handed over.
flow --config-kdl /etc/flow/config.kdl --upgrade &

# 3. Signal the old instance to hand over.
#    Do this promptly — the new process only waits about 6 seconds.
kill -SIGQUIT <old_pid>
```

On receiving `SIGQUIT`, the old process sends its listening file descriptors over the
upgrade socket, then gracefully drains and exits. The new process picks them up and takes
over.

## If it doesn't work

```
No incoming socket transfer, sleep 1s and try again
Giving up reading socket from: /tmp/flow-upgrade.sock, error: EAGAIN
```

This means the new process waited for the sockets and nobody sent them — **you didn't send
`SIGQUIT` to the old process**, or you sent it too late. Repeat the sequence and send the
signal within the ~6-second window.

Also note:

- **Signal the `flow` process itself.** If Flow is wrapped by a launcher script, `SIGQUIT`
  must reach the `flow` process, not the wrapper.
- **Linux only.** On macOS, Flow refuses to start with `--upgrade`.

## Docker

The graceful upgrade works by **replacing the running process** while keeping its listening
sockets open. That assumes a long-lived host process, which sits awkwardly inside a container
whose lifecycle is tied to PID 1 — when the old process exits, the container goes with it.

In containers, don't use `--upgrade`. **Roll the container instead**: start a new one, shift
traffic to it behind a load balancer, then retire the old one. That achieves the same
zero-downtime result using the orchestration you already have.
