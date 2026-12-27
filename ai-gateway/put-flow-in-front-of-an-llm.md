> **AI gateway guides:** [LLM provider](put-flow-in-front-of-an-llm.md) • [MCP server](put-flow-in-front-of-an-mcp-server.md) • [Agent](put-flow-in-front-of-an-agent.md)

# Put Flow in front of an LLM provider

Send all model calls of your applications through one place, where you decide who may call and how much. Answers still stream to the application as the model writes them.

You need Flow and a license file, see [Getting Started](../getting-started/README.md), and an API key of your provider. The example uses OpenAI. Without a key, you can still follow it: the answer is then the provider's own `401`.

## 1. Configure Flow

Save this as `llm.kdl`:

```kdl
system {
    dns-resolver {
        ip-version "ipv4"
    }
}

services {
    Llm {
        listeners {
            "127.0.0.1:8080"
        }
        routes {
            route {
                name "openai"
                match {
                    path-prefix "/v1"
                }
                allowed-methods "GET" "POST"
                allowed-protocols "http" "h1"
                connectors {
                    "api.openai.com:443" tls-sni="api.openai.com"
                }
                path-control {
                    request-filters {
                        filter kind="rate-limit" key-from="source-ip" \
                            max-tokens=20 refill-qty=10 refill-interval-ms=1000 \
                            max-buckets=10000 threads=2
                        filter kind="request-size-limit" max-body-size="10MB"
                    }
                    upstream-request {
                        filter kind="header-transform" {
                            upsert {
                                header name="Host" value="api.openai.com"
                            }
                        }
                    }
                }
            }
        }
    }
}
```

- The provider expects its own name in `Host`, so Flow sets it.
- Each client address can send 20 requests at once, and then 10 a second. `max-tokens` counts requests here, not the tokens of the model.
- There is no `read-timeout-secs` on the connector: a model can take a long time before its first word.

Start Flow:

```bash
flow --config-kdl llm.kdl --license-file /path/to/license.json
```

## 2. See it work

Applications keep sending the provider's key. Only the address changes, from `https://api.openai.com/v1` to `http://localhost:8080/v1`:

```bash
curl http://localhost:8080/v1/models -H "Authorization: Bearer $OPENAI_API_KEY"
```

Ask for a streamed answer, with a model from that list. The words arrive one after the other:

```bash
curl -N http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer $OPENAI_API_KEY" -H "Content-Type: application/json" \
  -d '{"model": "<model>", "stream": true, "messages": [{"role": "user", "content": "Count to ten"}]}'
```

Most SDKs have a setting for the address, often called the base URL.

## Let only your applications in

Give each application a token of its own. `Authorization` already carries the provider's key, so the application sends its token in another header, here `X-App-Token: Bearer <token>`. Replace the `rate-limit` filter with these two:

```kdl
filter kind="token-auth" token-header-names="x-app-token" {
    issuers {
        issuer name="https://issuer.example.com" \
            hmac-secret-path="./jwt.secret" algorithm="HS256" \
            audience="https://llm.example.com"
    }
}
filter kind="rate-limit" key-from="client-id" \
    max-tokens=20 refill-qty=10 refill-interval-ms=1000 \
    max-buckets=10000 threads=2
```

Each application now has its own limit, and Flow removes `X-App-Token` before the request goes to the provider. [Secure an API](../data-plane/secure-an-api.md) shows how to create the secret and a token.

## Add a second provider

Give it its own path, and remove that path before the request goes out. For Anthropic, add this route:

```kdl
route {
    name "anthropic"
    match {
        path-prefix "/anthropic"
    }
    allowed-methods "GET" "POST"
    allowed-protocols "http" "h1"
    connectors {
        "api.anthropic.com:443" tls-sni="api.anthropic.com"
    }
    path-control {
        upstream-request {
            filter kind="uri-transform" strip-prefix="/anthropic"
            filter kind="header-transform" {
                upsert {
                    header name="Host" value="api.anthropic.com"
                }
            }
        }
    }
}
```

Its address for applications is `http://localhost:8080/anthropic`.

## Before you go live

- **TLS:** requests carry API keys, so serve HTTPS before other machines use this address. See [TLS and HTTP/2](../data-plane/tls-and-http2.md).
- **Prompts and answers** pass through unchanged. Flow does not read them.

> **Planned:** limits on model tokens and spend, model routing and provider failover. See [Roadmap](../roadmap.md#gateways).

## Next steps

- [LLM traffic](llm.md): what Flow carries today
- [Limit traffic](../data-plane/limit-traffic.md) and [Rate limiting](../policies/rate-limiting.md)
- [Metrics](../operations/metrics.md): requests, errors and open streams
