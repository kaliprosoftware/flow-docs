> **Data plane guides:** [Handle backend failures](handle-backend-failures.md) • [Secure an API](secure-an-api.md) • [Limit traffic](limit-traffic.md) • [Limit by customer plan](limit-by-plan.md) • [TLS and HTTP/2](tls-and-http2.md) • [gRPC](grpc.md) • [Streaming and WebSocket](streaming-and-websocket.md)

# Streaming and WebSocket

Carry connections that stay open: Server-Sent Events (SSE), where the server keeps sending, and WebSocket, where both sides do. At the end, you see both arrive through Flow piece by piece.

> **Preview:** WebSocket passthrough. See [Roadmap](../roadmap.md#protocols).

You need Flow and a license file, see [Getting Started](../getting-started/README.md), and [Node.js](https://nodejs.org) for a test backend.

## 1. Start a test backend

Save this as `stream.js`. It sends one event a second on `/events`, and one WebSocket message a second on `/ws`. It needs no packages:

```js
const http = require('http');
const crypto = require('crypto');

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'content-type': 'text/event-stream' });
  let n = 0;
  const timer = setInterval(() => res.write(`data: event ${++n}\n\n`), 1000);
  res.on('close', () => clearInterval(timer));
});

server.on('upgrade', (req, socket) => {
  const accept = crypto.createHash('sha1')
    .update(req.headers['sec-websocket-key'] + '258EAFA5-E914-47DA-95CA-C5AB0DC85B11').digest('base64');
  socket.write('HTTP/1.1 101 Switching Protocols\r\nConnection: Upgrade\r\nUpgrade: websocket\r\n' +
    `Sec-WebSocket-Accept: ${accept}\r\n\r\n`);
  let n = 0;
  const timer = setInterval(() => {
    const text = Buffer.from(`message ${++n}`);
    socket.write(Buffer.concat([Buffer.from([0x81, text.length]), text]));
  }, 1000);
  socket.on('close', () => clearInterval(timer));
  socket.on('error', () => {});
});

server.listen(3001, '127.0.0.1');
```

Start it in its own terminal:

```bash
node stream.js
```

## 2. Configure Flow

Save this as `streaming.kdl`:

```kdl
services {
    Realtime {
        listeners {
            "0.0.0.0:8080"
        }
        routes {
            route {
                name "events"
                match {
                    path-prefix "/events"
                }
                allowed-methods "GET"
                allowed-protocols "http" "h1"
                connectors {
                    "127.0.0.1:3001"
                }
            }
            route {
                name "ws"
                match {
                    path-prefix "/ws"
                }
                allowed-methods "GET"
                allowed-protocols "http" "h1"
                downstream-read-timeout "None"
                connectors {
                    "127.0.0.1:3001"
                }
            }
        }
    }
}
```

Two settings matter for connections that can be quiet:

- **`downstream-read-timeout "None"` on the WebSocket route.** Otherwise Flow closes the connection when the client sends nothing for 60 seconds. SSE does not need it.
- **No `read-timeout-secs` or `write-timeout-secs` on the connectors.** They close a stream that is quiet for that long.

Start Flow:

```bash
flow --config-kdl streaming.kdl --license-file /path/to/license.json
```

## 3. See it work

The events arrive one by one. Stop with Ctrl-C:

```bash
curl -N http://localhost:8080/events
```

For WebSocket, save this as `client.js`. It needs Node.js 22 or later:

```js
const ws = new WebSocket('ws://localhost:8080/ws');
ws.onmessage = (message) => console.log(message.data);
ws.onclose = () => console.log('closed');
```

```bash
node client.js
```

`message 1`, `message 2` and so on arrive, one a second.

## Before you go live

- **Upgrades and restarts** cut the connections that are still open after [`shutdown-timeout-secs`](../configuration/system.md), so clients should reconnect.
- **Policies** such as authentication and rate limits check the request that opens the connection, not each message in it.

## Reference

### Server-Sent Events (SSE)

- **HTTP/1.1 and HTTP/2** both work. On HTTP/2, each event stream is one of many on a shared connection.
- **No route setting is needed.** The 60-second `downstream-read-timeout` applies to the client's request, not to the stream, for a `GET` and for a `POST` with a body, as LLM APIs use.
- **To drop HTTP/1.1 clients that stop reading,** set [`downstream-write-timeout`](../configuration/routes.md#downstream-write-timeout-optional) on the route. It is off by default.
- **To notice a dead HTTP/2 backend,** set `h2-ping-interval-secs` on the connector. It does not close a quiet stream:

```kdl
connectors {
    "10.0.0.6:8443" tls-sni="events-backend.example.com" proto="h2-or-h1" h2-ping-interval-secs=30
}
```

### WebSocket

- The upgrade request passes through. After the `101` answer, the connection is a stream of bytes in both directions.
- Policies run on the upgrade request, not on the messages. [Request size limit](../policies/request-size-limit.md) applies to the upgrade request only, and [Response size limit](../policies/response-size-limit.md) not at all.
- Flow does not negotiate subprotocols, send pings or look inside messages.
- Pings from the backend do not keep a quiet client connected, so `downstream-read-timeout "None"` is needed.
- WebSocket over HTTP/2 (RFC 8441) is not supported.

You can also select WebSocket requests by header:

```kdl
match {
    header name="Upgrade" value-regex="(?i)^websocket$"
}
```

## Next steps

- [Streaming counts](../control-plane/request-counts.md#streaming-counts): see connections, messages, events and how long they stay open on the control plane
- [Choosing timeouts by traffic type](../configuration/routes.md#choosing-timeouts-by-traffic-type)
- [Secure an API](secure-an-api.md): only let clients with a valid token connect
