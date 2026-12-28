# Rate limiting

Limits how many requests are accepted. A client over its limit gets `429 Too Many Requests`, and the request doesn't reach your backend. `key-from` decides who shares a limit: each client address, each signed-in client, each customer plan, or everyone together.

**Phase:** `request-filters`

> **Step by step:** [Limit traffic](../data-plane/limit-traffic.md) sets a limit for each client address, and [Limit by customer plan](../data-plane/limit-by-plan.md) gives each plan its own.

## Quick example

```kdl
request-filters {
    filter kind="rate-limit" key-from="source-ip" \
        max-tokens=100 refill-qty=10 refill-interval-ms=100 \
        max-buckets=50000 threads=8
}
```

Each client address can send 100 requests at once, and 100 per second over time.

## Options

| Option | Default | Meaning |
|---|---|---|
| `key-from` | required | Who shares a limit, see [below](#choose-who-shares-a-limit) |
| `max-tokens` | required | How many requests can be sent at once (the size of the bucket) |
| `refill-qty` | required | How many requests are given back at each refill |
| `refill-interval-ms` | required | Time between refills, in milliseconds |
| `max-buckets` | required, except for `uri-group` | How many clients Flow keeps count of, at least 1. See [Set `max-buckets`](#set-max-buckets). |
| `threads` | `1` | Set it to the same number as [`threads-per-service`](../configuration/system.md) |
| `pattern` | required for `uri` and `uri-group` | Regular expression. Only paths that match are limited. |
| `composite-fields` | required for `composite` | The [fields](#composite-a-combination) to combine |

When the thing to count by is missing from a request:

| Option | For | Default | Meaning |
|---|---|---|---|
| `missing-key` | `header:<name>`, `composite` | `"reject"` | `"reject"` refuses the request, `"skip"` lets it through without a limit |
| `missing-key-status` | `header:<name>`, `composite` | `400` | Status of the refusal, 400 to 499. Not allowed with `"skip"`. |
| `missing-tier` | `jwt-claim:<name>` | `"reject"` | The same choice, for a token without a usable tier |
| `missing-tier-status` | `jwt-claim:<name>` | `400` | Status of the refusal, 400 to 499. Not allowed with `"skip"`. |

For limits that come from a token:

| Option | Where | Meaning |
|---|---|---|
| `name`, `max-tokens`, `refill-qty`, `refill-interval-ms` | each `tier` in `tiers` | The numbers for one tier. All are required. |
| `max-tokens-claim`, `refill-qty-claim` | `claim` in `override-claims` | The claims with a client's own numbers |
| `max-tokens-ceiling`, `refill-qty-ceiling` | `claim` in `override-claims` | The highest number a token can ask for. No maximum if left out. |

`override-claims` has one `claim`, with all its settings.

## How it works

Each client has a **bucket** of tokens:

- It starts full, with `max-tokens`.
- Every request takes one token.
- Every `refill-interval-ms`, `refill-qty` tokens are added, up to `max-tokens`.
- When it is empty, requests are refused at once with `429` and a `Retry-After` header. Flow never delays or queues a request.

This gives you two limits to set:

| Limit | Set by | With `max-tokens=50 refill-qty=5 refill-interval-ms=200` |
|---|---|---|
| **Burst:** how many requests can come at once | `max-tokens` | 50 requests |
| **Sustained rate:** how many per second over time | `refill-qty` ÷ `refill-interval-ms` × 1000 | 25 per second |

### Choose the numbers

- **`max-tokens` is not a rate.** With `max-tokens=1000`, a client Flow hasn't seen before can send 1,000 requests at once. Choose the burst that your backend can take.
- **An empty bucket fills up step by step.** With `refill-qty=1 refill-interval-ms=60000`, a client that has used everything gets one request back per minute, not a full bucket.
- **Keep `max-tokens` at least as high as `refill-qty`.** What doesn't fit in the bucket is lost: `max-tokens=2 refill-qty=5` gives 2 requests per refill, not 5.
- **A short burst can get a `429` even when the average rate is below the limit.** Raise `max-tokens` if your normal clients see this.

## Choose who shares a limit

| `key-from` | One limit for each | Use it to |
|---|---|---|
| [`"source-ip"`](#source-ip-each-client-address) | client address | Stop one client from using up your API |
| [`"client-id"`](#client-id-each-signed-in-client) | signed-in client | Give each user or application the same limit |
| [`"jwt-claim:<name>"`](#jwt-claim-each-customer-plan) | signed-in client, with numbers for its tier | Give each customer plan its own limit |
| [`"header:<name>"`](#header-each-value-of-a-header) | value of a request header | Limit by a tenant header, for example |
| [`"uri"`](#uri-and-uri-group-paths) | path | Stop one busy path from slowing down the others |
| [`"uri-group"`](#uri-and-uri-group-paths) | nothing: everyone shares one | Limit the total load on a backend |
| [`"composite"`](#composite-a-combination) | combination of the above | Limit each client separately on each route, for example |

### `source-ip`: each client address

See the [quick example](#quick-example).

Behind a proxy, CDN or load balancer, all connections come from its address, so all clients would share one limit. Set `trusted-proxies` and `real-ip-source` so that Flow uses the real address: see [Real client IP](../configuration/system.md#real-client-ip). Connections over a Unix domain socket have no address, and share one limit.

### `client-id`: each signed-in client

Needs [`token-auth`](token-auth.md) before it, which says who the client is. Flow [refuses the configuration](order.md#order-checks-when-the-configuration-loads) otherwise.

```kdl
request-filters {
    filter kind="token-auth" {
        issuers {
            ...
        }
    }
    filter kind="rate-limit" key-from="client-id" \
        max-tokens=200 refill-qty=20 refill-interval-ms=1000 \
        max-buckets=100000 threads=8
}
```

### `jwt-claim`: each customer plan

Reads the client's tier from its token, and uses the numbers you set for that tier. Each client still has a limit of its own. For a guide with a configuration to try, see [Limit by customer plan](../data-plane/limit-by-plan.md).

```kdl
request-filters {
    filter kind="token-auth" expose-claims=true {
        issuers {
            ...
        }
    }
    filter kind="rate-limit" key-from="jwt-claim:plan" \
        max-tokens=5 refill-qty=1 refill-interval-ms=1000 \
        max-buckets=100000 threads=8 {
        tiers {
            tier name="pro"  max-tokens=1000 refill-qty=100 refill-interval-ms=100
            tier name="free" max-tokens=10   refill-qty=1   refill-interval-ms=1000
        }
    }
}
```

- **`token-auth` must come first, in the same `request-filters` block, with `expose-claims=true`.** Flow refuses to start otherwise.
- **The tier must match a `name` exactly,** including upper and lower case. A number in the token matches too: `2` matches `name="2"`.
- **A tier you haven't listed** gets the filter's own `max-tokens`, `refill-qty` and `refill-interval-ms`.
- **A token without a usable tier** is refused with `400`, unless you set `missing-tier`. Usable means text or a number.
- **A client that changes tier** starts with a new, full bucket.

#### Names of claims

The same rules apply to `key-from`, `max-tokens-claim` and `refill-qty-claim`:

| Claim in the token | Write | Why |
|---|---|---|
| `"plan": "pro"` | `plan` | The name of the claim |
| `"meta": { "billing": { "tier": "pro" } }` | `/meta/billing/tier` | A path starts with `/`, with a `/` between levels ([JSON Pointer](https://www.rfc-editor.org/rfc/rfc6901)) |
| `"https://myapp.example.com/tier": "pro"` | `https://myapp.example.com/tier` | It doesn't start with `/`, so it is one name |
| `"org/div": { "tier": "pro" }` | `/org~1div/tier` | In a path, write `/` in a name as `~1`, and `~` as `~0` |

### `header`: each value of a header

```kdl
request-filters {
    filter kind="rate-limit" key-from="header:X-Tenant-ID" \
        max-tokens=500 refill-qty=50 refill-interval-ms=1000 \
        max-buckets=50000 threads=8
}
```

A request without the header is refused with `400`, unless you set [`missing-key`](#when-there-is-nothing-to-count-by).

### `uri` and `uri-group`: paths

With `uri`, each path that matches `pattern` has a limit of its own, shared by all clients:

```kdl
request-filters {
    filter kind="rate-limit" key-from="uri" pattern="^/reports/" \
        max-tokens=20 refill-qty=2 refill-interval-ms=500 \
        max-buckets=10000 threads=8
}
```

With `uri-group`, all paths that match `pattern` share one limit. It needs no `max-buckets` or `threads`:

```kdl
request-filters {
    filter kind="rate-limit" key-from="uri-group" pattern="^/reports/" \
        max-tokens=50 refill-qty=5 refill-interval-ms=200
}
```

### `composite`: a combination

One limit for each combination of the fields. Here, each client has a separate limit on each route:

```kdl
request-filters {
    filter kind="token-auth" {
        issuers {
            ...
        }
    }
    filter kind="rate-limit" key-from="composite" \
        max-tokens=10 refill-qty=1 refill-interval-ms=100 \
        max-buckets=50000 threads=8 {
        composite-fields {
            field name="client-id"
            field name="route-path"
        }
    }
}
```

All combinations get the same numbers. For different numbers on each route, put a `rate-limit` filter in each route instead.

| Field | Counts by |
|---|---|
| `"source-ip"` | Client address |
| `"uri"` | Path of the request |
| `"client-id"` | Signed-in client. Needs `token-auth` before it. |
| `"route-path"` | The route that matched |
| `"header:<name>"` | Value of a request header |

## Per-client limits from JWT claims — `override-claims`

A token can carry its client's own numbers, for example for a customer with a contract of its own. Add an `override-claims` block that says which claims hold them. It works with every `key-from` except `uri-group`, where everyone shares one limit.

```kdl
request-filters {
    filter kind="token-auth" expose-claims=true {
        issuers {
            ...
        }
    }
    filter kind="rate-limit" key-from="client-id" \
        max-tokens=100 refill-qty=10 refill-interval-ms=1000 \
        max-buckets=100000 threads=8 {
        override-claims {
            claim max-tokens-claim="rl_max_tokens" max-tokens-ceiling=10000 \
                  refill-qty-claim="rl_refill_qty" refill-qty-ceiling=1000
        }
    }
}
```

| The token has | `max-tokens` | `refill-qty` |
|---|---|---|
| `"rl_max_tokens": 8000, "rl_refill_qty": 800` | 8000 | 800 |
| `"rl_max_tokens": 8000` | 8000 | 10, from the filter |
| `"rl_max_tokens": 20000` | 10000, the ceiling | 10, from the filter |
| `"rl_max_tokens": 8000.5` | 100, from the filter | 10, from the filter |
| Neither | 100, from the filter | 10, from the filter |

- **Set both ceilings.** Without them, a token can ask for any number.
- **Use whole numbers,** such as `8000` or `"8000"`. Flow ignores anything else without a message, so if a client doesn't get its own numbers, check the token first.
- **With `tiers`,** a client's own numbers win over its tier's, and the tier's win over the filter's.
- **`refill-interval-ms`** always comes from the tier or the filter, never from the token.
- `token-auth` must come first, in the same `request-filters` block, with `expose-claims=true`, as for tiers.

## When there is nothing to count by

| `key-from` | When | What happens |
|---|---|---|
| `client-id` | No signed-in client | `401`. This can't be changed. |
| `header:<name>` | The header is missing | `400`, or what `missing-key` and `missing-key-status` say |
| `composite` | One of the fields is missing | The same |
| `jwt-claim:<name>` | The token has no usable tier | `400`, or what `missing-tier` and `missing-tier-status` say |
| `uri`, `uri-group` | The path doesn't match `pattern` | Not limited by this filter |

For example, to answer `401` when a header is missing:

```kdl
filter kind="rate-limit" key-from="header:X-API-Key" missing-key-status=401 \
    max-tokens=100 refill-qty=10 refill-interval-ms=1000 \
    max-buckets=50000 threads=8
```

Or to let those requests through without a limit:

```kdl
filter kind="rate-limit" key-from="header:X-Tenant-ID" missing-key="skip" \
    max-tokens=500 refill-qty=50 refill-interval-ms=1000 \
    max-buckets=50000 threads=8
```

## Set `max-buckets`

Flow keeps one bucket for each client, path or header value, and `max-buckets` is how many it keeps. When there are more, the one that was used longest ago is dropped, and that client starts again with a full bucket.

**Set it well above the number of clients that are active at the same time.** If it is too low, clients keep getting full buckets and the limit stops working. Flow refuses to start without `max-buckets`, except for `uri-group`, where everyone shares one bucket.

## Several limits together

You can use several `rate-limit` filters, in the service, in a route, or both. Each one counts on its own, and a request must pass all of them. See [Stacking the same policy multiple times](order.md#stacking-the-same-policy-multiple-times).

With several Flow instances, each one also counts on its own: see [Multiple instances](../operations/behavior.md#multiple-instances).

## Try it

Send 20 requests at the same time to a route with a small limit:

```bash
for i in $(seq 20); do curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/echo & done; wait
```

When the bucket is empty, the answers change from `200` to `429`.

## Related

- [Limit traffic](../data-plane/limit-traffic.md) and [Limit by customer plan](../data-plane/limit-by-plan.md): guides with a complete configuration
- [`rate-limit-tiers.kdl`](../examples/rate-limit-tiers.kdl): an example to run
- [Token authentication](token-auth.md): says who the client is
- [IP restriction](ip-restriction.md): block an address completely
- [Metrics queries](../operations/metrics-queries.md#security-data): see how many requests are refused
- [All policies](README.md)
