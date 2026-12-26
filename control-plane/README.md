> **Control plane:** [Overview](README.md) • [Configuration](configuration.md) • [Request counts](request-counts.md) • [API](api.md)

# Control plane

The control plane gives you one place to see all your Flow instances: which ones are running, and how many requests they serve. It is a separate program, `flow-control-plane`, that runs next to Flow. In these pages, a **data plane** is one running Flow instance.

> **Preview:** The control plane. See [Roadmap](../roadmap.md#control-plane).

## What it shows

| Page | Answers |
|---|---|
| Home | Is everything connected, and which data planes need attention? |
| Data planes | Which data planes are there, in what state, on which host, with which version? Each has its own page. |
| [Request counts](request-counts.md) | How many requests were served, did something change, when, and where? |

The same information is available to scripts through the [API](api.md).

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

You need a TLS certificate and its key for the hostname that Flow will connect to, such as `control.example.com`.

1. Create a group key:

   ```bash
   openssl rand -hex 32
   ```

2. Write the control plane's configuration, for example `/etc/flow-control-plane/config.kdl`. It contains the key, so make it readable only by the user that runs the control plane.

   ```kdl
   cluster {
       listen "0.0.0.0:443"
       tls {
           cert-path "/etc/flow-control-plane/server.pem"
           key-path "/etc/flow-control-plane/server.key"
       }
       groups {
           group "acme-production" {
               key "<the group key>"
           }
       }
   }

   ui {
       listen "127.0.0.1:9445"
   }
   ```

3. Check the file, then start the control plane:

   ```bash
   flow-control-plane --config-kdl /etc/flow-control-plane/config.kdl --validate-configs
   ```

   ```bash
   flow-control-plane --config-kdl /etc/flow-control-plane/config.kdl
   ```

4. On each Flow server, save the same group key in a file such as `/etc/flow/group.key`, and add this to Flow's configuration:

   <!-- check-docs: skip -->
   ```kdl
   system {
       control-plane {
           url "https://control.example.com"
           group-key-file "/etc/flow/group.key"
       }
   }
   ```

   If the certificate comes from a private CA, also set `ca-cert-path`. See [`control-plane`](../configuration/system.md#control-plane) for every setting.

5. Restart Flow. Its log says `control plane: connected`.

6. On the control plane's machine, open `http://localhost:9445`. The data plane is in the list.

## States of a data plane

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
