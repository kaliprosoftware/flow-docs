> **AI gateway guides:** [LLM provider](put-flow-in-front-of-an-llm.md) • [MCP server](put-flow-in-front-of-an-mcp-server.md) • [Agent](put-flow-in-front-of-an-agent.md)

# Put Flow in front of an MCP server

Decide who can use an MCP server, and how often. At the end, only clients with a valid token can call its tools, and one expensive tool has a stricter limit.

You need Flow and a license file, see [Getting Started](../getting-started/README.md), `openssl`, and [Node.js](https://nodejs.org) for a test server. It works for servers that use the Streamable HTTP transport. If you have one, skip step 1 and use its address.

## 1. Start a test server

Save this as `mcp.js`. It answers two kinds of message, and needs no packages:

```js
const http = require('http');

const tools = ['get_weather', 'create_report'].map((name) => ({ name, inputSchema: { type: 'object' } }));

http.createServer((req, res) => {
  let body = '';
  req.on('data', (part) => (body += part));
  req.on('end', () => {
    const { id, method, params } = JSON.parse(body);
    const result = method === 'tools/list'
      ? { tools }
      : { content: [{ type: 'text', text: `${params.name} done` }] };
    res.writeHead(200, { 'content-type': 'application/json' });
    res.end(JSON.stringify({ jsonrpc: '2.0', id, result }) + '\n');
  });
}).listen(3001, '127.0.0.1');
```

Start it in its own terminal:

```bash
node mcp.js
```

## 2. Configure Flow

Create a secret that signs the test tokens:

```bash
openssl rand -hex 32 | tr -d '\n' > jwt.secret
```

Save this as `mcp.kdl` in the same folder:

```kdl
services {
    Mcp {
        listeners {
            "127.0.0.1:8080"
        }
        routes {
            route {
                name "mcp"
                match {
                    path-prefix "/mcp"
                }
                allowed-methods "GET" "POST" "DELETE"
                allowed-protocols "http" "h1"
                connectors {
                    "127.0.0.1:3001"
                }
                path-control {
                    request-filters {
                        filter kind="token-auth" {
                            issuers {
                                issuer name="https://issuer.example.com" \
                                    hmac-secret-path="./jwt.secret" algorithm="HS256" \
                                    audience="https://mcp.example.com"
                            }
                        }
                        filter kind="rate-limit" key-from="client-id" \
                            max-tokens=60 refill-qty=10 refill-interval-ms=1000 \
                            max-buckets=10000 threads=2
                    }
                }
            }
            route {
                name "mcp-create-report"
                match {
                    path-prefix "/mcp"
                    header name="Mcp-Name" value-regex="^create_report$"
                }
                allowed-methods "POST"
                allowed-protocols "http" "h1"
                connectors {
                    "127.0.0.1:3001"
                }
                path-control {
                    request-filters {
                        filter kind="token-auth" {
                            issuers {
                                issuer name="https://issuer.example.com" \
                                    hmac-secret-path="./jwt.secret" algorithm="HS256" \
                                    audience="https://mcp.example.com"
                            }
                        }
                        filter kind="rate-limit" key-from="client-id" \
                            max-tokens=2 refill-qty=1 refill-interval-ms=60000 \
                            max-buckets=10000 threads=2
                    }
                }
            }
        }
    }
}
```

- **The first route** takes every call. A client can send 60 at once, and then 10 a second.
- **The second route** takes only calls of the tool `create_report`: 2 at once, and then 1 a minute. Flow sees the tool in the `Mcp-Name` header, which MCP clients send since protocol version 2026-07-28. Servers of that version refuse a call whose header does not match its message.
- **`GET` and `DELETE`** are for clients of earlier versions.
- **There is no `read-timeout-secs`** on the connectors: a tool can work for a long time before it answers.

Start Flow:

```bash
flow --config-kdl mcp.kdl --license-file /path/to/license.json
```

## 3. See it work

In another terminal, in the same folder, list the tools without a token. The answer is `401`:

```bash
curl -i http://localhost:8080/mcp -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/list"}'
```

Create a token that is valid for an hour:

```bash
b64() { openssl base64 -A | tr '+/' '-_' | tr -d '='; }
HEADER=$(printf '{"alg":"HS256","typ":"JWT"}' | b64)
CLAIMS=$(printf '{"iss":"https://issuer.example.com","aud":"https://mcp.example.com","sub":"client-1","exp":%s}' $(($(date +%s) + 3600)) | b64)
SIGNATURE=$(printf '%s.%s' "$HEADER" "$CLAIMS" | openssl dgst -sha256 -hmac "$(cat jwt.secret)" -binary | b64)
TOKEN="$HEADER.$CLAIMS.$SIGNATURE"
```

With it, you get the list:

```bash
curl http://localhost:8080/mcp -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -H "Mcp-Method: tools/list" \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/list"}'
```

Call the expensive tool three times. The third answer is `429`:

```bash
for i in 1 2 3; do
  curl -s -w "%{http_code}\n" http://localhost:8080/mcp -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" -H "Mcp-Method: tools/call" -H "Mcp-Name: create_report" \
    -d '{"jsonrpc": "2.0", "id": 2, "method": "tools/call", "params": {"name": "create_report", "arguments": {}}}'
done
```

In your MCP client, use Flow's address, `http://localhost:8080/mcp`, and add the header `Authorization: Bearer <token>`.

## Before you go live

- **Tokens:** In production, let your identity provider create the tokens: see [Use your identity provider](../data-plane/secure-an-api.md#use-your-identity-provider).
- **TLS:** requests carry tokens, so serve HTTPS. See [TLS and HTTP/2](../data-plane/tls-and-http2.md).
- **The token stops at Flow.** Your server does not get it, unless you set [`strip-token=false`](../policies/token-auth.md#strip-token).
- **Several servers:** give each its own path, such as `/mcp/weather`, and remove it with [URI transform](../policies/uri-transform.md) if the server expects another one.

> **Planned:** access control per tool. See [Roadmap](../roadmap.md#gateways).

## Next steps

- [MCP traffic](mcp.md): what Flow carries today
- [Token authentication](../policies/token-auth.md) and [Rate limiting](../policies/rate-limiting.md)
- [Routing](../configuration/routing.md): every way to match a request
