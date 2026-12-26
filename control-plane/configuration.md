> **Control plane:** [Overview](README.md) • [Configuration](configuration.md) • [Request counts](request-counts.md) • [API](api.md)

# Control plane configuration

The file that `flow-control-plane` starts with. For the settings on Flow's side, see [`control-plane`](../configuration/system.md#control-plane) in the `system` block.

```kdl
// Where data planes connect.
cluster {
    listen "0.0.0.0:443"
    tls {
        cert-path "/etc/flow-control-plane/server.pem"
        key-path "/etc/flow-control-plane/server.key"
    }
    groups {
        group "acme-production" {
            key "<random key>"
        }
        group "acme-staging" {
            key "<another random key>"
            remove-after-secs 7200
        }
    }
}

// The API, for scripts.
api {
    listen "127.0.0.1:9444"
    tls {
        cert-path "/etc/flow-control-plane/api.pem"
        key-path "/etc/flow-control-plane/api.key"
    }
}

// The page, for a browser.
ui {
    listen "127.0.0.1:9445"
}
```

A change needs a restart of the control plane. Flow keeps serving meanwhile, and connects again by itself. An unknown setting, or one that is set twice, is refused with its line number.

## Command line

| Option | Meaning |
|---|---|
| `--config-kdl <PATH>` | The configuration file. Required. |
| `--validate-configs` | Check the file, the certificates and the keys, then exit without starting |
| `--version` | Print the version |

The control plane logs to stdout. `SIGTERM` and Ctrl-C stop it.

## `cluster`

Required. The connection with data planes, always over TLS.

| Setting | Default | Meaning |
|---|---|---|
| `listen` | `"0.0.0.0:443"` | `IP:port` where data planes connect |
| `tls` | required | `cert-path` and `key-path`, both PEM files. The certificate must cover the hostname in Flow's `url`. |
| `groups` | required | At least one `group` |

### `groups`

| Setting | Default | Meaning |
|---|---|---|
| `group "<name>"` | required | 1 to 63 lowercase letters, digits, `-`, `_` or `.`, and unique |
| `key` | required | One or two keys per group, each at least 32 characters without spaces, and used in only one place. Create one with `openssl rand -hex 32`. |
| `remove-after-secs` | `3600` | How long a data plane stays in the list after it stopped or was lost. A whole number, 1 or more. |

### Replacing a group key

A group can have two keys at once, so a key can be replaced while every data plane stays connected or connects again by itself:

1. Add the new key next to the old one, and restart the control plane.
2. Put the new key in the `group-key-file` of each Flow. Flow reads the file again every 60 seconds and uses the new key for its next connection. If the key is in the environment instead, restart Flow with the new one.
3. Remove the old key, and restart the control plane.

## `api` and `ui`

`api` serves the [API](api.md). `ui` serves the page, and the same API for it. Each is off unless its block is present.

| Setting | Default | Meaning |
|---|---|---|
| `listen` | required | `127.0.0.1:<port>` or `[::1]:<port>` |
| `tls` | off, plain HTTP | `cert-path` and `key-path`, to use HTTPS. The certificate must cover the name in the address, such as `localhost`. |

Both answer only to the names `localhost`, `127.0.0.1` and `[::1]`.
