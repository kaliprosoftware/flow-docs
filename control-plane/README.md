> **Control plane:** [Overview](README.md) • [Connect a data plane](connect-a-data-plane.md) • [Replace a group key](replace-a-group-key.md) • [Check a configuration](check-a-configuration.md) • [Configuration](configuration.md) • [Request counts](request-counts.md) • [API](api.md)

# Control plane

The control plane gives you one place to see all your Flow instances: which ones are running, and how many requests they serve. It is a separate program, `flow-control-plane`, that runs next to Flow. In these pages, a **data plane** is one running Flow instance.

> **Preview:** The control plane. See [Roadmap](../roadmap.md#control-plane).

## What it shows

<p align="center"><img src="../images/control-plane-home.png" alt="The Home page of the Flow control plane, with sample data: how many data planes are connected, lost and stopped, the state of each data plane group, and the Flow versions in use" width="900" /></p>

| Page | Answers |
|---|---|
| Home | Is everything connected, and which data planes need attention? |
| Data planes | Which data planes are there, in what state, on which host, with which version? Each has its own page. |
| [Request counts](request-counts.md) | How many requests were served, did something change, when, and where? How much passed through [WebSocket, gRPC and SSE](request-counts.md#streaming-counts)? |
| [Check configuration](check-a-configuration.md) | Is this Flow configuration file written correctly, and if not, which lines are wrong? |

All of this is also available to scripts through the [API](api.md).

## How it connects

- **Flow opens the connection**, over TLS, and keeps it open. The control plane never connects to Flow, so you open no port on your gateways.
- **Traffic never passes through it.** Flow loads its own configuration file and keeps serving when the control plane cannot be reached. It then tries again by itself.
- **Groups:** a data plane belongs to a *data plane group*, such as `acme-production`. All data planes of a group use the same secret, the *group key*, and the control plane knows the group from the key.

Flow sends only this:

| Sent | Used for |
|---|---|
| Hostname, Flow version and start time | The list of data planes |
| License ID | The page of one data plane. It is an identifier, not the license file. |
| An ID that is new each time Flow starts | Telling two runs of Flow apart |
| [Request counts](request-counts.md) per hour, and the server's time zone | The Request counts page |

URLs, headers, bodies, client addresses and your configuration are never sent.

## Set it up

- **[Connect a data plane](connect-a-data-plane.md):** try it on one computer, then set it up on your servers
- **[Replace a group key](replace-a-group-key.md):** without stopping traffic
- **[Check a configuration](check-a-configuration.md):** find the mistakes in a file before you use it

## States of a data plane

<p align="center"><img src="../images/control-plane-data-planes.png" alt="The Data planes page of the Flow control plane, with sample data: each data plane with its state, hostname, group, version, how long it has been running and when it was last seen" width="900" /></p>

| State | Meaning |
|---|---|
| Connected | In contact now. Flow reports every 10 seconds. |
| Lost | Contact ended without a clean stop, or three reports in a row were missed. Flow may still be serving traffic. |
| Stopped | Flow shut down cleanly |

A data plane that is lost or stopped leaves the list after an hour. [`remove-after-secs`](configuration.md#groups) changes that. A restarted Flow is a new entry.

## If a data plane does not connect

Flow logs each problem once and keeps trying.

| Flow's log | Check |
|---|---|
| `control plane: refused this data plane` with `Unauthenticated` | The group key is not one of the keys in the control plane's configuration |
| `control plane: refused this data plane` with `FailedPrecondition` | The versions of Flow and the control plane do not fit together |
| `control plane: not connected, retrying` | The URL and port, a firewall between the two, and that the certificate covers the hostname in `url` and comes from a CA that Flow trusts |

After a refusal, Flow tries again after `reconnect-max-delay-secs`, or as soon as it reads a changed key.
