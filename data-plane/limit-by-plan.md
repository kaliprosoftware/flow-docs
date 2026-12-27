> **Data plane guides:** [Handle backend failures](handle-backend-failures.md) • [Secure an API](secure-an-api.md) • [Limit traffic](limit-traffic.md) • [Limit by customer plan](limit-by-plan.md) • [TLS and HTTP/2](tls-and-http2.md) • [gRPC](grpc.md) • [Streaming and WebSocket](streaming-and-websocket.md)

# Limit by customer plan

Give each customer plan its own limit, such as a low one for `free` and a higher one for `pro`. Flow reads the plan from the customer's token. At the end, a `free` customer who sends 10 requests at once gets `429` for some of them, and a `pro` customer gets none.

You need Flow and a license file, see [Getting Started](../getting-started/README.md), and `openssl`. The backend is [httpbin.org](https://httpbin.org), a public service that sends back what it receives. Replace it with your own whenever you like.

## 1. Create a secret

It signs the test tokens:

```bash
openssl rand -hex 32 | tr -d '\n' > jwt.secret
```

## 2. Configure Flow

Save this as `plans.kdl` in the same folder:

```kdl
system {
    dns-resolver {
        ip-version "ipv4"
    }
}

services {
    Api {
        listeners {
            "127.0.0.1:8080"
        }
        routes {
            route {
                name "api"
                match {
                    path-prefix "/anything"
                }
                allowed-methods "GET" "POST"
                allowed-protocols "http" "h1"
                connectors {
                    // Replace with your own backend's address.
                    "httpbin.org:443" tls-sni="httpbin.org"
                }
                path-control {
                    request-filters {
                        // `expose-claims` lets the next filter read the token.
                        filter kind="token-auth" expose-claims=true {
                            issuers {
                                issuer name="https://issuer.example.com" \
                                    hmac-secret-path="./jwt.secret" algorithm="HS256" \
                                    audience="https://api.example.com"
                            }
                        }
                        filter kind="rate-limit" key-from="jwt-claim:plan" \
                            max-tokens=2 refill-qty=1 refill-interval-ms=1000 \
                            max-buckets=10000 threads=2 {
                            tiers {
                                tier name="free" max-tokens=3   refill-qty=1  refill-interval-ms=1000
                                tier name="pro"  max-tokens=100 refill-qty=10 refill-interval-ms=100
                            }
                        }
                    }
                }
            }
        }
    }
}
```

| Plan in the token | Requests at once | Over time |
|---|---|---|
| `free` | 3 | 1 per second |
| `pro` | 100 | 100 per second |
| Any other plan | 2 | 1 per second, from the filter itself |
| No plan | None: the answer is `400` | |

Every customer has a limit of its own. Two `free` customers don't share one. The numbers are small so that you can see the limit.

Start Flow:

```bash
flow --config-kdl plans.kdl --license-file /path/to/license.json
```

## 3. See it work

In a second terminal, in the same folder, create a token for a customer of each plan. Usually, your identity provider does this:

```bash
b64() { openssl base64 -A | tr '+/' '-_' | tr -d '='; }
token() {
  HEADER=$(printf '{"alg":"HS256","typ":"JWT"}' | b64)
  CLAIMS=$(printf '{"iss":"https://issuer.example.com","aud":"https://api.example.com","sub":"%s","plan":"%s","exp":%s}' "$1" "$2" $(($(date +%s) + 3600)) | b64)
  SIGNATURE=$(printf '%s.%s' "$HEADER" "$CLAIMS" | openssl dgst -sha256 -hmac "$(cat jwt.secret)" -binary | b64)
  echo "$HEADER.$CLAIMS.$SIGNATURE"
}
FREE=$(token customer-1 free)
PRO=$(token customer-2 pro)
```

Send 10 requests at the same time as the `free` customer:

```bash
for i in $(seq 10); do curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/anything -H "Authorization: Bearer $FREE" & done; wait
```

About 3 get `200` and the others `429`. Now do the same as the `pro` customer. None get `429`:

```bash
for i in $(seq 10); do curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/anything -H "Authorization: Bearer $PRO" & done; wait
```

## Use your identity provider

1. **Replace the issuer** with your provider's: see [Secure an API](secure-an-api.md#use-your-identity-provider).
2. **Add the plan to the token** as a custom claim. In Auth0 this is an Action, in Keycloak a protocol mapper, in Amazon Cognito a pre token generation trigger, and in Microsoft Entra ID a claims mapping policy.
3. **Write the claim's name in `key-from`,** after `jwt-claim:`. If your provider puts it inside an object or gives it a name like a web address, see [Names of claims](../policies/rate-limiting.md#names-of-claims).

## Give one customer its own limit

For a customer with a contract of its own, put the numbers in its token:

```json
{ "sub": "customer-3", "plan": "pro", "rl_max_tokens": 8000, "rl_refill_qty": 800 }
```

Then add `override-claims` next to `tiers`:

```kdl
filter kind="rate-limit" key-from="jwt-claim:plan" \
    max-tokens=2 refill-qty=1 refill-interval-ms=1000 \
    max-buckets=10000 threads=2 {
    tiers {
        tier name="free" max-tokens=3   refill-qty=1  refill-interval-ms=1000
        tier name="pro"  max-tokens=100 refill-qty=10 refill-interval-ms=100
    }
    override-claims {
        claim max-tokens-claim="rl_max_tokens" max-tokens-ceiling=10000 \
              refill-qty-claim="rl_refill_qty" refill-qty-ceiling=1000
    }
}
```

This customer can send 8,000 requests at once. Other `pro` customers keep the numbers of their plan. The ceilings are the most that any token can ask for. For the details, see [Per-client limits](../policies/rate-limiting.md#per-client-limits-from-jwt-claims--override-claims).

## Before you go live

- **Set `max-buckets`** well above the number of customers that are active at the same time: see [Set `max-buckets`](../policies/rate-limiting.md#set-max-buckets).
- **With several Flow instances,** each one counts on its own: see [Multiple instances](../operations/behavior.md#multiple-instances).

## Next steps

- [Rate limiting](../policies/rate-limiting.md): every setting, and how to choose the numbers
- [Token authentication](../policies/token-auth.md): every setting, several issuers, and required claims
- [Metrics queries](../operations/metrics-queries.md#security-data): see how many requests are refused
