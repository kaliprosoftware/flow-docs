> **AI gateway guides:** [LLM provider](put-flow-in-front-of-an-llm.md) • [MCP server](put-flow-in-front-of-an-mcp-server.md) • [Agent](put-flow-in-front-of-an-agent.md)

# Put Flow in front of an agent

Let other agents find your agent, and let only those with a valid token give it work. The example uses the Agent2Agent protocol (A2A), over JSON-RPC.

You need Flow and a license file, see [Getting Started](../getting-started/README.md), `openssl`, and [Node.js](https://nodejs.org) for a test agent. If you have an agent, skip step 1 and use its address and paths.

## 1. Start a test agent

An A2A agent has two parts: a public *agent card* that says what it does and where to reach it, and an address that takes messages. Save this as `agent.js`. It needs no packages:

```js
const http = require('http');

const card = {
  name: 'Test agent',
  description: 'Counts to three',
  version: '1.0.0',
  supportedInterfaces: [{ url: 'http://localhost:8080/a2a', protocolBinding: 'JSONRPC', protocolVersion: '1.0' }],
  capabilities: { streaming: true },
  defaultInputModes: ['text/plain'],
  defaultOutputModes: ['text/plain'],
  skills: [{ id: 'count', name: 'Count', description: 'Counts to three', tags: ['test'] }],
};

http.createServer((req, res) => {
  if (req.method === 'GET') {
    res.writeHead(200, { 'content-type': 'application/json' });
    return res.end(JSON.stringify(card) + '\n');
  }
  req.resume();
  res.writeHead(200, { 'content-type': 'text/event-stream' });
  const send = (result) => res.write(`data: ${JSON.stringify({ jsonrpc: '2.0', id: 1, result })}\n\n`);
  const ids = { taskId: 'task-1', contextId: 'context-1' };
  send({ task: { id: ids.taskId, contextId: ids.contextId, status: { state: 'TASK_STATE_WORKING' } } });
  let n = 0;
  const timer = setInterval(() => {
    n += 1;
    send({ artifactUpdate: { ...ids, artifact: { artifactId: 'count', parts: [{ text: `${n} ` }] }, append: n > 1, lastChunk: n === 3 } });
    if (n === 3) {
      clearInterval(timer);
      send({ statusUpdate: { ...ids, status: { state: 'TASK_STATE_COMPLETED' } } });
      res.end();
    }
  }, 1000);
}).listen(3001, '127.0.0.1');
```

The `url` in the card is Flow's address, not the agent's own. Other agents send their messages there, so with the agent's own address they would go around Flow.

Start it in its own terminal:

```bash
node agent.js
```

## 2. Configure Flow

Create a secret that signs the test tokens:

```bash
openssl rand -hex 32 | tr -d '\n' > jwt.secret
```

Save this as `agent.kdl` in the same folder:

```kdl
services {
    Agent {
        listeners {
            "127.0.0.1:8080"
        }
        routes {
            route {
                name "agent-card"
                match {
                    path-prefix "/.well-known/agent-card.json"
                }
                allowed-methods "GET"
                allowed-protocols "http" "h1"
                connectors {
                    "127.0.0.1:3001"
                }
            }
            route {
                name "agent-messages"
                match {
                    path-prefix "/a2a"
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
                                    audience="https://agent.example.com"
                            }
                        }
                        filter kind="rate-limit" key-from="client-id" \
                            max-tokens=20 refill-qty=5 refill-interval-ms=1000 \
                            max-buckets=10000 threads=2
                        filter kind="request-size-limit" max-body-size="1MB"
                    }
                }
            }
        }
    }
}
```

- **The card** is open to everyone.
- **Messages** need a token. Each caller can send 20 at once, and then 5 a second, up to 1 MB each.
- There is no `read-timeout-secs` on the connectors: an agent can work for a long time before it answers.

Start Flow:

```bash
flow --config-kdl agent.kdl --license-file /path/to/license.json
```

## 3. See it work

In another terminal, in the same folder, read the card:

```bash
curl http://localhost:8080/.well-known/agent-card.json
```

Send a message without a token. The answer is `401`:

```bash
curl -i http://localhost:8080/a2a -H "Content-Type: application/json" -d '{}'
```

Create a token that is valid for an hour:

```bash
b64() { openssl base64 -A | tr '+/' '-_' | tr -d '='; }
HEADER=$(printf '{"alg":"HS256","typ":"JWT"}' | b64)
CLAIMS=$(printf '{"iss":"https://issuer.example.com","aud":"https://agent.example.com","sub":"client-1","exp":%s}' $(($(date +%s) + 3600)) | b64)
SIGNATURE=$(printf '%s.%s' "$HEADER" "$CLAIMS" | openssl dgst -sha256 -hmac "$(cat jwt.secret)" -binary | b64)
TOKEN="$HEADER.$CLAIMS.$SIGNATURE"
```

Send the message with it. The agent starts a task, counts to three, one number a second, and says that the task is completed:

```bash
curl -N http://localhost:8080/a2a -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -H "A2A-Version: 1.0" \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "SendStreamingMessage", "params": {"message": {"messageId": "q1", "role": "ROLE_USER", "parts": [{"text": "Count"}]}}}'
```

## Before you go live

- **The card:** put Flow's public `https://` address in `url`, and say in `securitySchemes` that callers need a token.
- **Tokens:** In production, let your identity provider create the tokens: see [Use your identity provider](../data-plane/secure-an-api.md#use-your-identity-provider).
- **TLS:** requests carry tokens, so serve HTTPS. See [TLS and HTTP/2](../data-plane/tls-and-http2.md).
- **Calls that your agent makes,** to a model or to tools, can go through Flow too: see the guides for an [LLM provider](put-flow-in-front-of-an-llm.md) and an [MCP server](put-flow-in-front-of-an-mcp-server.md).

> **Planned:** limits on how many steps an agent may take, and following a task across agents. See [Roadmap](../roadmap.md#gateways).

## Next steps

- [Agent traffic](agents.md): what Flow carries today
- [Handle backend failures](../data-plane/handle-backend-failures.md): run more than one instance of your agent
- [gRPC](../data-plane/grpc.md): for agents that use A2A over gRPC
