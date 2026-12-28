# Token authentication

Lets only requests with a valid token through. Others get `401 Unauthorized`, and never reach your backend.

| Mode | For | How Flow checks the token |
|---|---|---|
| `jwt` (default) | JSON Web Tokens (JWT) | Itself, with your identity provider's keys or a key file |
| `introspection` | Opaque tokens, which only your identity provider can read | Asks your identity provider about each token ([RFC 7662](https://www.rfc-editor.org/rfc/rfc7662)) |

**Phase:** `request-filters`

> **Step by step:** [Secure an API](../data-plane/secure-an-api.md) has a complete configuration, a test token, and what to check when you get a `401`.

## Quick example — JWT mode

```kdl
request-filters {
    filter kind="token-auth" {
        issuers {
            issuer name="https://idp.example.com" \
                jwks-uri="https://idp.example.com/.well-known/jwks.json" \
                algorithm="RS256" \
                audience="https://api.example.com"
        }
    }
}
```

Clients send `Authorization: Bearer <token>`. Flow gets the provider's keys from `jwks-uri` and keeps them up to date.

## Quick example — introspection mode

```kdl
request-filters {
    filter kind="token-auth" mode="introspection" \
        introspection-uri="https://idp.example.com/oauth/introspect" \
        client-id="flow-gateway" client-secret-env="FLOW_IDP_SECRET"
}
```

Flow signs in to the provider with `client-id` and the secret in the environment variable `FLOW_IDP_SECRET`, and accepts the token if the answer has `"active": true`.

## Options

### Both modes

| Option | Default | Meaning |
|---|---|---|
| `mode` | `"jwt"` | `"jwt"` or `"introspection"` |
| `token-header-names` | `"authorization"` | Headers to look for the token in, separated by commas. See [Where the token comes from](#where-the-token-comes-from). |
| `token-scheme` | `"Bearer"` | The word before the token in the header, in upper or lower case. `"none"` if there is only the token. |
| `token-cookie-names` | none | Cookies to look in, instead of headers |
| `token-query-names` | none | Query parameters to look in, instead of headers |
| `client-id-claim` | `"sub"` | The claim that says who the client is. See [Who the client is](#who-the-client-is). |
| `tenant-id-claim` | none | The claim with the client's tenant |
| `scopes-claim`, `roles-claim` | none | The claims with the client's scopes and roles |
| `expose-claims` | `false` | Let later policies read all claims of the token |
| `strip-token` | `true` | Remove the token before the request goes to your backend. See [below](#strip-token). |
| `skip-preflight` | `false` | Let a browser's CORS preflight through without a token. See [below](#requests-from-browsers). |
| `realm` | the first issuer's `name`, or `"api"` in introspection mode | The name of your API in the `WWW-Authenticate` header of a `401` |
| `jwks-verify-cache-size` | `10000` | How many accepted tokens Flow remembers, at least 1. See [below](#how-long-flow-remembers-a-token). |

### JWT mode: each `issuer`

An `issuers` block needs at least one `issuer`.

| Option | Default | Meaning |
|---|---|---|
| `name` | required | The issuer, exactly as in the token's `iss`, including a `/` at the end if there is one |
| `algorithm` | required | `RS256`, `RS384`, `RS512`, `PS256`, `PS384`, `PS512`, `ES256`, `ES384`, `EdDSA`, `HS256`, `HS384` or `HS512` |
| `jwks-uri` | one of these three | Address of the provider's public keys |
| `public-key-path` | one of these three | A file with a public key (PEM), for all algorithms except `HS…` |
| `hmac-secret-path` | one of these three | A file with a shared secret, for `HS…` algorithms |
| `jwks-ca-cert-path` | your system's CAs | CA certificate for `jwks-uri`, if it uses an internal one |
| `audience` | not checked | Which API the token must be for. With several, separated by commas, one of them must be in the token's `aud`. Can't be empty. |

### JWT mode: checks

| Option | Default | Meaning |
|---|---|---|
| `leeway-secs` | `0` | How many seconds your clocks may differ when Flow checks `exp` and `nbf`, up to 300 |
| `max-expiration-secs` | `"none"` | Refuse tokens that are valid for longer than this from now. See [below](#limit-how-long-tokens-are-valid). |
| `required-claims` | none | Claims that the token must have, separated by commas. Flow checks that they are there, not their value. |

### JWT mode: keys from `jwks-uri`

| Option | Default | Meaning |
|---|---|---|
| `jwks-refresh-secs` | `300` | How often Flow gets the keys again, at least 1 |
| `jwks-min-refresh-secs` | `180` | Shortest time between extra refreshes, when a token uses a key that Flow doesn't know |
| `jwks-max-stale-secs` | `3600` | How long Flow keeps using its keys when it can't refresh them |
| `jwks-required-at-startup` | `true` | Refuse to start if the keys can't be fetched. With `false`, Flow starts, and answers `503` until it has them. |

### Introspection mode

| Option | Default | Meaning |
|---|---|---|
| `introspection-uri` | required | Address where the provider answers questions about tokens, starting with `https://` or `http://` |
| `client-id` | required | Flow's name at the provider |
| `client-secret-env` | required | The environment variable with Flow's secret. If it isn't set, every request gets `503`. |
| `cache-ttl-secs` | `30` | How long Flow remembers that a token is active |

An `issuers` block is not allowed in this mode. The options for JWT mode have no effect, and Flow logs a warning if you set one. It does the same for introspection options in JWT mode.

## Where the token comes from

Use **one** of `token-header-names`, `token-cookie-names` and `token-query-names`. Flow refuses to start with more than one.

You can list several names, for example while clients move from one header to another:

```kdl
filter kind="token-auth" token-header-names="authorization,x-api-token" {
    issuers {
        ...
    }
}
```

- **Every header needs the same scheme.** Here, `x-api-token` must also contain `Bearer <token>`.
- **Two different tokens in one request get a `401`.** Flow doesn't choose between them. The same token twice is fine.

A header is the best choice when you have one:

- **Cookies** are sent by the browser with requests from other sites too, so protect your site against cross-site request forgery, for example with `SameSite`.
- **Query parameters** end up in logs and in the browser's history.

## Issuers and keys

For each request, Flow finds the `issuer` whose `name` is the token's `iss`, and checks the token with that issuer's key. So one API can accept tokens from several providers:

```kdl
filter kind="token-auth" {
    issuers {
        issuer name="https://idp-a.example.com" \
            jwks-uri="https://idp-a.example.com/keys" algorithm="RS256"
        issuer name="https://idp-b.example.com" \
            hmac-secret-path="/etc/flow/keys/b.secret" algorithm="HS256"
    }
}
```

A token must have `iss` and `exp`, and `aud` if you set `audience`. It must not be expired, and `nbf`, if it has one, must be in the past.

### Which key to use

| Your provider | Use |
|---|---|
| Publishes its keys, like Auth0, Okta, Keycloak and most others | `jwks-uri`. New keys work without a change in Flow. |
| Gives you a public key | `public-key-path` |
| Shares a secret with you | `hmac-secret-path`. Flow uses every byte of the file, so it must not end with a new line. |

Files are read when Flow starts. To change a key, replace the file and restart Flow.

### Why you set the algorithm

A token says itself which algorithm it uses, but whoever made it can write anything there. An attacker could use a provider's public key, which everyone knows, as an `HS256` secret and sign a token with it. Flow only accepts the algorithm in your configuration, so such a token is refused.

### When the provider changes its keys

- **A new key:** the first token that uses it gets a `401`, and Flow gets the keys again right away, but not more often than every `jwks-min-refresh-secs`. After that, tokens with the new key are accepted.
- **A key that was removed or replaced:** tokens signed with it are refused after Flow's next refresh, which is at most `jwks-refresh-secs` away.

### When the provider can't be reached

Flow keeps using the keys it has for `jwks-max-stale-secs`. After that, tokens it doesn't [remember](#how-long-flow-remembers-a-token) get `503`, not `401`, because nothing is wrong with the token.

### The same `jwks-uri` in several filters

Flow gets the keys once for all of them. The filters must have the same `algorithm`, `jwks-ca-cert-path` and `jwks-…` settings, except `jwks-verify-cache-size`, or Flow refuses to start.

## Limit how long tokens are valid

If your provider creates tokens that are valid for a long time, a stolen one can be used for a long time. `max-expiration-secs` refuses tokens whose `exp` is further away than this. With one hour:

```kdl
filter kind="token-auth" max-expiration-secs=3600 {
    issuers {
        ...
    }
}
```

| The token expires in | Result |
|---|---|
| 30 minutes | Accepted |
| 24 hours | `401` |

Flow looks at the time that is left, not at when the token was created. The 24-hour token is accepted in its last hour.

## Who the client is

Flow reads these from an accepted token, for the policies after it:

| From the claim | Used by |
|---|---|
| `client-id-claim`, usually `sub` | [Rate limiting](rate-limiting.md#client-id-each-signed-in-client) and [caching](cache-response.md#identity-isolation) for each client |
| `tenant-id-claim` | [Caching](cache-response.md#identity-isolation) for each tenant |
| Any claim, with `expose-claims=true` | [Limits for each customer plan](rate-limiting.md#jwt-claim-each-customer-plan), [limits from the token](rate-limiting.md#per-client-limits-from-jwt-claims--override-claims), and [caching by a claim](cache-response.md#nested-jwt-claims) |

`scopes-claim`, `roles-claim`, and the claims `groups` and `jti` are read too, but no policy uses them.

```kdl
filter kind="token-auth" client-id-claim="azp" tenant-id-claim="org_id" {
    issuers {
        ...
    }
}
```

`client-id-claim` and `tenant-id-claim` can also be a path to a claim inside an object, such as `/context/tenant/id`: see [Names of claims](rate-limiting.md#names-of-claims). The value must be text or a number.

## What your backend gets

### `strip-token`

Flow removes the headers in `token-header-names` before it sends the request on. Set `strip-token=false` if your backend needs the token. A token in a cookie or a query parameter is always sent on.

## Requests from browsers

Before some requests, a browser asks for permission with a CORS preflight, which never has a token. There are two ways to let it through:

- **Flow answers it:** use a [`cors`](cors.md) block. You don't need `skip-preflight`.
- **Your backend answers it:** set `skip-preflight=true`, and allow `OPTIONS` on the route.

## How long Flow remembers a token

Checking a signature takes time, so Flow remembers the tokens it has accepted, up to `jwks-verify-cache-size`. It stores a hash, not the token itself.

| Mode | An accepted token is remembered |
|---|---|
| `jwt` | Until it expires, or until Flow refreshes its issuer's keys (`jwks-refresh-secs`) |
| `introspection` | For `cache-ttl-secs` |

During that time, Flow accepts the token without checking it again. In introspection mode, a lower `cache-ttl-secs` makes Flow notice sooner that your provider has withdrawn a token.

## Responses

| When | Status | `WWW-Authenticate` |
|---|---|---|
| No token | `401` | `Bearer realm="…"` |
| Two different tokens | `401` | `Bearer realm="…", error="invalid_request"` |
| The token isn't valid: expired, wrong issuer, audience, signature or key, a missing claim, or not active | `401` | `Bearer realm="…", error="invalid_token"` |
| Flow can't check the token: its keys are too old, or the introspection address can't be reached or doesn't answer `200` | `503` | none |

A `401` doesn't say what is wrong with the token, so that it can't help an attacker. Flow writes the reason to its log at the `debug` level. On a gRPC route, the answers are `UNAUTHENTICATED` and `UNAVAILABLE`.

## Related

- [Secure an API](../data-plane/secure-an-api.md): a guide with a complete configuration and a test token
- [Limit by customer plan](../data-plane/limit-by-plan.md): use a claim to choose the limit
- [CORS](cors.md): for web apps on another site
- [IP restriction](ip-restriction.md): also limit which addresses can call the API
- [Order of the filters](order.md#order-checks-when-the-configuration-loads): which policies must come after this one
- [All policies](README.md)
