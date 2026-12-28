> **Control plane:** [Overview](README.md) • [Connect a data plane](connect-a-data-plane.md) • [Replace a group key](replace-a-group-key.md) • [Check a configuration](check-a-configuration.md) • [Configuration](configuration.md) • [Request counts](request-counts.md) • [API](api.md)

# Connect a data plane

Start a control plane, connect one Flow to it, and see that Flow in the list. You try it on one computer first. The last section says what changes on your servers.

> **Preview:** The control plane. See [Roadmap](../roadmap.md#control-plane).

You need Flow and a license file, see [Getting Started](../getting-started/README.md), the `flow-control-plane` program from the [same release](https://github.com/kaliprosoftware/flow-docs/releases/latest), and `openssl`. Do every step in the same folder.

## 1. Create certificates and a group key

Flow connects over TLS and checks the certificate of the control plane. For this test, create your own certificate authority (CA):

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 30 -subj "/CN=Test CA" -keyout ca.key -out ca.pem
```

Then a certificate for `localhost`, signed by it:

```bash
openssl req -new -newkey rsa:2048 -nodes -subj "/CN=localhost" -keyout server.key -out server.csr
printf "subjectAltName=DNS:localhost\nextendedKeyUsage=serverAuth\n" > server.ext
openssl x509 -req -in server.csr -CA ca.pem -CAkey ca.key -CAcreateserial -days 30 -extfile server.ext -out server.pem
```

The group key is the secret that lets a Flow join a group. Create it, and show it:

```bash
openssl rand -hex 32 | tr -d '\n' > group.key
cat group.key
```

## 2. Start the control plane

Save this as `control-plane.kdl`, with your group key in it:

```kdl
cluster {
    listen "127.0.0.1:9443"
    tls {
        cert-path "server.pem"
        key-path "server.key"
    }
    groups {
        group "test" {
            key "<the group key>"
        }
    }
}

ui {
    listen "127.0.0.1:9445"
}
```

The file contains a secret, so let only yourself read it. Then start the control plane:

```bash
chmod 600 control-plane.kdl
flow-control-plane --config-kdl control-plane.kdl
```

## 3. Connect Flow

Save this as `gateway.kdl`:

```kdl
system {
    dns-resolver {
        ip-version "ipv4"
    }
    control-plane {
        url "https://localhost:9443"
        group-key-file "group.key"
        ca-cert-path "ca.pem"
    }
}

services {
    Demo {
        listeners {
            "0.0.0.0:8080"
        }
        routes {
            route {
                name "anything"
                match {
                    path-prefix "/"
                }
                allowed-methods "GET"
                allowed-protocols "http" "h1"
                connectors {
                    // Replace with your own backend's address.
                    "httpbin.org:443" tls-sni="httpbin.org"
                }
            }
        }
    }
}
```

Start Flow in a second terminal. If a Flow from the quick start is still running, stop it first, because both use port 8080:

```bash
flow --config-kdl gateway.kdl --license-file /path/to/license.json
```

Its log says `control plane: connected`. If it does not, see [If a data plane does not connect](README.md#if-a-data-plane-does-not-connect).

## 4. See it work

Open `http://localhost:9445` in a browser. Your Flow is in the list of data planes, in state Connected.

Send a few requests. Within about 10 seconds, they are on the Request counts page:

```bash
for i in $(seq 5); do curl -s -o /dev/null http://localhost:8080/anything; done
```

Now stop the control plane with Ctrl-C, and send the requests again. Flow still answers them: traffic does not depend on the control plane. Start it again, and Flow connects by itself within a minute.

## On your servers

| | On one computer | On your servers |
|---|---|---|
| Certificate | For `localhost`, from your test CA | For the control plane's hostname, such as `control.example.com`. With a public CA, leave out `ca-cert-path`. |
| `listen` in `cluster` | `127.0.0.1:9443` | `0.0.0.0:443`, reachable from every Flow server |
| `url` in Flow | `https://localhost:9443` | `https://control.example.com` |
| Group | `test` | One per deployment, such as `acme-production`, each with its own key |
| Files | In one folder | Full paths, such as `/etc/flow/group.key`, readable only by the user that runs the program |

All Flow instances of a group use the same key. Flow opens the connection, so the Flow servers need no new open port.

The page answers only on the control plane's own machine. To open it from your computer, use an SSH tunnel, then go to `http://localhost:9445`:

```bash
ssh -L 9445:127.0.0.1:9445 control.example.com
```

## Next steps

- [Replace a group key](replace-a-group-key.md)
- [Request counts](request-counts.md): what is counted, and how to read the page
- [Control plane configuration](configuration.md) and [Flow's `control-plane` settings](../configuration/system.md#control-plane)
