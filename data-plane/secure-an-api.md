> **Data plane guides:** [Handle backend failures](handle-backend-failures.md) • [Secure an API](secure-an-api.md) • [Limit traffic](limit-traffic.md) • [Limit by customer plan](limit-by-plan.md) • [TLS and HTTP/2](tls-and-http2.md) • [gRPC](grpc.md) • [Streaming and WebSocket](streaming-and-websocket.md)

# Secure an API

Serve an API over HTTPS, and accept only requests with a valid token. At the end, a request without a token gets `401`, and one with a token reaches the backend.

You need Flow and a license file, see [Getting Started](../getting-started/README.md), and `openssl`. The backend is [httpbin.org](https://httpbin.org), a public service that sends back what it receives. Replace it with your own whenever you like.

## 1. Create a certificate and a secret

A certificate for `localhost`, only for trying this out:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 30 -subj "/CN=localhost" -keyout key.pem -out cert.pem
```

A secret that signs the test tokens:

```bash
openssl rand -hex 32 | tr -d '\n' > jwt.secret
```

## 2. Configure Flow

Save this as `secure.kdl` in the same folder:

```kdl
system {
    dns-resolver {
        ip-version "ipv4"
    }
}

services {
    Api {
        listeners {
            "0.0.0.0:8443" cert-path="./cert.pem" key-path="./key.pem" offer-h2=true
        }
        routes {
            route {
                name "api"
                match {
                    path-prefix "/anything"
                }
                allowed-methods "GET" "POST"
                allowed-protocols "https" "h1" "h2"
                connectors {
                    // Replace with your own backend's address.
                    "httpbin.org:443" tls-sni="httpbin.org"
                }
                path-control {
                    request-filters {
                        filter kind="token-auth" {
                            issuers {
                                issuer name="https://issuer.example.com" \
                                    hmac-secret-path="./jwt.secret" algorithm="HS256" \
                                    audience="https://api.example.com"
                            }
                        }
                    }
                }
            }
        }
    }
}
```

- `name` is the issuer. It must be the same as `iss` in the token.
- `audience` says which API the token is for. It must be in the token's `aud`.

Start Flow:

```bash
flow --config-kdl secure.kdl --license-file /path/to/license.json
```

## 3. See it work

In a second terminal, in the same folder, send a request without a token. The answer is `401`:

```bash
curl -k -i https://localhost:8443/anything
```

`-k` accepts the test certificate. Leave it out when you use a real one.

Now create a token that is valid for an hour. Usually, your identity provider does this:

```bash
b64() { openssl base64 -A | tr '+/' '-_' | tr -d '='; }
HEADER=$(printf '{"alg":"HS256","typ":"JWT"}' | b64)
CLAIMS=$(printf '{"iss":"https://issuer.example.com","aud":"https://api.example.com","sub":"client-1","exp":%s}' $(($(date +%s) + 3600)) | b64)
SIGNATURE=$(printf '%s.%s' "$HEADER" "$CLAIMS" | openssl dgst -sha256 -hmac "$(cat jwt.secret)" -binary | b64)
TOKEN="$HEADER.$CLAIMS.$SIGNATURE"
```

Send it with the request. The answer is `200`:

```bash
curl -k -i https://localhost:8443/anything -H "Authorization: Bearer $TOKEN"
```

## Use your identity provider

With a provider such as Auth0, Okta or Keycloak, Flow fetches the public keys itself, and you need no shared secret. Replace the issuer:

```kdl
issuer name="https://idp.example.com/" \
    jwks-uri="https://idp.example.com/.well-known/jwks.json" \
    algorithm="RS256" \
    audience="https://api.example.com"
```

Copy `name` exactly as your provider writes it in `iss`, including a `/` at the end if there is one. For tokens that are not JWTs, Flow can ask the provider about each one: see [introspection mode](../policies/token-auth.md#quick-example--introspection-mode).

## If you get a 401 with a token

The `WWW-Authenticate` header of the answer says what is wrong:

| It contains | Check |
|---|---|
| Only `realm` | The token was not sent. The header must be `Authorization: Bearer <token>`. |
| `error="invalid_request"` | The request has two different tokens. Send one. |
| `error="invalid_token"` | `iss` and `aud` against `name` and `audience`, whether the token has expired, and that it is signed with the configured key and algorithm |

## Next steps

- [Token authentication](../policies/token-auth.md): every setting, several issuers, and required claims
- [Limit traffic](limit-traffic.md): give each authenticated client its own limit
- [IP restriction](../policies/ip-restriction.md): also limit which addresses can call the API
- [`http-to-https.kdl`](../examples/http-to-https.kdl): send clients that use `http://` to `https://`
