> **Control plane:** [Overview](README.md) • [Connect a data plane](connect-a-data-plane.md) • [Replace a group key](replace-a-group-key.md) • [Check a configuration](check-a-configuration.md) • [Configuration](configuration.md) • [Request counts](request-counts.md) • [API](api.md)

# Check a configuration

The Check configuration page finds the mistakes in a Flow configuration file before you use it. It uses the same rules as Flow and shows every mistake it finds next to your file, with its line.

<p align="center"><img src="../images/control-plane-check-configuration.png" alt="The Check configuration page of the Flow control plane, with an example file: 5 errors and 3 warnings, each with its line, next to the text of the file with those lines marked" width="900" /></p>

Your file is checked in memory. It is never stored, logged or sent to a data plane.

## Check a file

You need a running control plane with its [page turned on](configuration.md#api-and-ui). [Connect a data plane](connect-a-data-plane.md) shows how to start one. No data plane has to be connected.

1. Open the control plane in a browser and choose **Check configuration** in the menu.
2. Choose your file, drop it on the box, or paste its text. It can be up to 1 MB.
3. Choose **Check**.

Choose a mistake to go to its line. **Change the file** takes you back to the text, to correct it and check again.

## Try an example

Paste this configuration. It has three mistakes:

<!-- check-docs: skip -->
```kdl
services {
    Shop {
        listeners {
            "0.0.0.0:8080"
        }
        routes {
            route {
                name "Orders API"
                match {
                    path-prefix "/orders/"
                }
                allowed-methods "GET" "POST"
                allowed-protocols "htp"
                connectors {
                    "10.0.4.11:9000"
                }
            }
        }
    }
}
```

The page shows **2 errors and 1 warning**:

| Line | Message | What to do |
|---|---|---|
| 8 | `route name "Orders API" is invalid: must start with a lowercase letter or a digit` | Use a name such as `orders-api` |
| 13 | `'htp' is not a valid protocol. Use: http, https, h1, h2, grpc, grpcs` | Write `http` |
| 10, a warning | `path-prefix "/orders/" ends in '/'` … | Remove the last `/` |

With all three corrected, the page says **No mistakes found**:

```kdl
services {
    Shop {
        listeners {
            "0.0.0.0:8080"
        }
        routes {
            route {
                name "orders-api"
                match {
                    path-prefix "/orders"
                }
                allowed-methods "GET" "POST"
                allowed-protocols "http"
                connectors {
                    "10.0.4.11:9000"
                }
            }
        }
    }
}
```

Check again after each correction. Some mistakes can only be found once others are gone. For example, the filters of a route are checked when its name and protocols are right.

## Read the result

| Result | Meaning |
|---|---|
| Errors | Flow does not start with this file |
| Warnings | Flow starts, but something is probably not what you meant |
| No mistakes found | The file is valid, as far as it can be checked here |
| This is not valid KDL | The text itself is broken, so only this mistake is shown |

A missing `}` is a common cause of the last one. The line shown is where the open block starts, and the missing `}` is somewhere after it.

## More mistakes it finds

| In the file | Message |
|---|---|
| A misspelled setting: `filter kind="ip-restriction" alow="10.0.0.0/8"` | `ip-restriction: unknown setting 'alow'`, with the settings it has |
| A filter in the wrong block: `timing-header` in `request-filters` | `filter 'timing-header' is not valid in request-filters`, with the block it belongs in |
| `rate-limit` by `client-id` written before `token-auth` | `invalid request-filter order`, with [the order to use](../policies/order.md) |

## What it cannot check

- **The computer that runs Flow:** certificate and key files, environment variables, hostnames, and whether a port is free
- **Your backends:** whether they can be reached, and how they answer

To check the files and variables too, run [`flow --validate-configs`](../configuration/cli.md#--validate-configs) on that computer. It is also the simplest check in CI.

To check files from a script through the control plane, use the [API](api.md#post-apicheck).
