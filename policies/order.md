# Policy order

Which policy runs first, what Flow checks when it starts, and how to use the same policy more than once. For the list of policies and where each one goes, see [Policies](README.md).

## What happens to a request

1. **Route matching** — Flow picks the best-matching route. No match → `502` immediately, no
   filter runs at all. If only the method doesn't match → `405`.
2. **Protocol enforcement** — the matched route's `allowed-protocols` is checked. A mismatch
   returns `426`/`400`, still before any filter runs.
   **CORS preflight** — on a route with [`cors`](cors.md), a browser's preflight request is answered here, before any filter, because it carries no credentials. It is not forwarded.
3. **Service-level `request-filters`**, in the order they're written.
4. **Route-level `request-filters`** (for the matched route only), in the order they're
   written — only reached if every service-level filter passed.
5. **Response cache lookup** (the matched route's [`cache-response`](cache-response.md), if it has one) — only reached if every filter above passed. A hit is answered here and the backend is not contacted; a miss continues to the backend.

**This is a first-reject-wins chain.** The moment one filter rejects the request (or errors),
every filter after it — in that phase, at that scope — is skipped entirely. It doesn't matter
whether the later filter would also have rejected the request or not; it never runs, so it
never gets the chance to log, count, or otherwise act on that request.

**Service level always runs before route level.** If the same kind of policy is attached both
on the service and on a specific route, the service-level instance evaluates first.

## A good default order

For `request-filters`, from first to last:

1. [`correlation-id`](correlation-id.md), so that every later rejection is logged with the ID.
2. Cheap checks that need only the request: [`ip-restriction`](ip-restriction.md), and a [`rate-limit`](rate-limiting.md) keyed by source IP, URI or header.
3. [`token-auth`](token-auth.md), which sets the caller's identity.
4. Policies that need the identity or should not run for an unauthenticated caller: a `rate-limit` keyed by client or claim, and [`request-size-limit`](request-size-limit.md).

[`request-termination`](request-termination.md) and [`redirect`](redirect.md) go wherever their purpose says: first for something that applies to everyone, after `token-auth` for something only known callers should see. Some positions are not yours to choose because Flow fixes them: a [cache](cache-response.md) hit is only ever served after all of the above have passed, and the [response size limit](response-size-limit.md) is checked before the other response modifiers.

## Order checks when the configuration loads

Flow checks each route's request-filter order (the service's filters, then the route's) when it loads the configuration, and again in `--validate-configs`.

**Refused with an error** (the configuration cannot do what it says):

| Problem | Why |
|---|---|
| A [`rate-limit`](rate-limiting.md) keyed by `client-id`, a JWT claim, or a `composite` that includes `client-id`, with no [`token-auth`](token-auth.md) before it | Only `token-auth` sets the caller's identity, so the limit would never see one. |
| A [`cache-response`](cache-response.md) with `identity-from` of `client-id`, `tenant-id` or a claim, on a route with no `token-auth` | The cache would never find an identity and so would never engage. |
| `token-auth` written after the policy that reads the identity | The identity is not set yet when that policy runs. |

**Allowed, with a warning** (a log line at startup; the configuration still loads):

| Order | Why it is probably a mistake |
|---|---|
| [`request-size-limit`](request-size-limit.md) before `token-auth` | A caller who is not authenticated can learn the limit from a `413`. |
| [`ip-restriction`](ip-restriction.md), or a `rate-limit` keyed by source IP, URI or header and without `override-claims`, after `token-auth` | Tokens are verified for callers that this cheaper check would have rejected. |
| [`correlation-id`](correlation-id.md) that is not the first filter | Requests rejected by the filters before it are logged without a correlation ID. |
| Any filter (or the route's [cache](cache-response.md)) written after a [`redirect`](redirect.md), or after a [`request-termination`](request-termination.md) without a `trigger` | The earlier filter answers every request, so the later ones never run. The warning names them. |
| A [`header-transform`](header-transform.md), [`timing-header`](timing-header.md) or [`uri-transform`](uri-transform.md) filter in `upstream-request`/`upstream-response` on a route where `redirect` or an un-triggered `request-termination` answers every request in `request-filters` | The backend is never contacted, so neither phase ever runs. |
| [`correlation-id`](correlation-id.md) `echo-downstream=true` written before that same kind of answer-every-request filter | The ID is still generated and set, but the response is sent before the echo would be added, so the echo never reaches the client. |

Any other order is yours to choose. For example, [`request-termination`](request-termination.md) can go before `token-auth` (a maintenance switch that answers everyone the same, though the filters after it then never run, which the warning above reports) or after it (so that only authenticated callers see it).

## Worked example

```kdl
services {
    MyGateway {
        path-control {
            request-filters {
                filter kind="ip-restriction" deny="203.0.113.0/24"
                filter kind="rate-limit" key-from="source-ip" max-tokens=100 refill-qty=10 refill-interval-ms=100 max-buckets=50000 threads=8
            }
        }

        routes {
            route {
                name "api"
                match {
                    path-prefix "/api"
                }
                path-control {
                    request-filters {
                        filter kind="token-auth" {
                            issuers {
                                issuer name="https://idp.example.com" \
                                    jwks-uri="https://idp.example.com/.well-known/jwks.json" \
                                    algorithm="RS256"
                            }
                        }
                    }
                }
                ...
            }
        }
    }
}
```

A request to `/api` is checked in exactly this order:

1. Routed to this `route` (path-prefix `/api` matches) and its protocol checked.
2. **`ip-restriction`** (service level, written first) — a client IP in `203.0.113.0/24` is
   rejected here. The `rate-limit` and `token-auth` filters never run for that request —
   an attacker in the blocked range never even gets to try presenting a token.
3. **`rate-limit`** (service level, written second) — only reached if the IP wasn't blocked.
   A client over its quota is rejected here; `token-auth` still never runs —
   Flow never bothers verifying a token for a request it's about to rate-limit anyway.
4. **`token-auth`** (route level) — only reached once both service-level filters passed.
   Missing/invalid token → `401`/`503` here, and the request never reaches your backend.

Only a request that clears all three — not CIDR-blocked, not rate-limited, and carrying a valid
token — reaches `upstream-request`/`upstream-response` phase filters and then your backend.

**Ordering has real cost implications.** Putting cheap, high-rejection-rate checks first (an IP
block list, a rate limiter) means expensive checks (JWT signature verification, especially
RSA/ECDSA) never run for traffic that was going to be rejected anyway. Putting `token-auth`
first instead would mean verifying a signature for every request, even ones from an IP you were
always going to block — usually wasted work. There's no automatic reordering by cost; this is a
config choice you make by write order.

## Stacking the same policy multiple times

Each filter declaration is an independent instance. You can list the same `kind` more than once
— at the same scope, across scopes, or both — and each instance runs as a separate check with
its own state. There is no cross-instance aggregation.

**Multiple instances at the same scope** are all evaluated in order. A request must pass every
one of them. This is the correct way to enforce several independent dimensions simultaneously:

```kdl
request-filters {
    // Per-IP guard — one noisy address cannot starve others
    filter kind="rate-limit" key-from="source-ip" \
        max-tokens=100 refill-qty=10 refill-interval-ms=100 \
        max-buckets=50000 threads=8
    // Says which client it is
    filter kind="token-auth" {
        issuers {
            issuer name="https://idp.example.com" \
                jwks-uri="https://idp.example.com/.well-known/jwks.json" \
                algorithm="RS256"
        }
    }
    // Per-client quota — each authenticated client gets its own budget
    filter kind="rate-limit" key-from="client-id" \
        max-tokens=500 refill-qty=50 refill-interval-ms=1000 \
        max-buckets=100000 threads=8
}
```

Both limits apply independently. A client that exceeds its per-IP allowance is rejected by the
first filter and the others never run. A client within its IP allowance but over its client
quota is passed by the first and rejected by the last.

**Instances at different scopes** (service + route) also both apply, subject to the
first-reject-wins rule. The service-level instance runs first and acts as an outer cap; the
route-level instance runs second and acts as a tighter inner cap for that route:

```kdl
services {
    MyGateway {
        // Outer cap — all routes, all clients
        path-control {
            request-filters {
                filter kind="rate-limit" key-from="source-ip" \
                    max-tokens=200 refill-qty=20 refill-interval-ms=1000 \
                    max-buckets=50000 threads=8
            }
        }
        routes {
            route {
                name "api-export"
                match {
                    path-prefix "/api/export"
                }
                // Inner cap — tighter limit on this expensive route only
                path-control {
                    request-filters {
                        // Says which client it is
                        filter kind="token-auth" {
                            issuers {
                                issuer name="https://idp.example.com" \
                                    jwks-uri="https://idp.example.com/.well-known/jwks.json" \
                                    algorithm="RS256"
                            }
                        }
                        filter kind="rate-limit" key-from="client-id" \
                            max-tokens=5 refill-qty=1 refill-interval-ms=60000 \
                            max-buckets=10000 threads=8
                    }
                }
                // ...
            }
        }
    }
}
```

A request to `/api/export` must clear both: the service-level IP cap, then the route-level
client cap. A request to any other route only sees the service-level cap.

**Buckets are never shared.** Two `rate-limit` declarations with the same `key-from` maintain
completely separate bucket stores — traffic consumed against one has no effect on the other.

## Related

- [Policies](README.md): all policies, and the block each one goes in
- [Rate limiting](rate-limiting.md) and [Token authentication](token-auth.md): the two policies whose order matters most
