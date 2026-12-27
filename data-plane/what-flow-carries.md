# What Flow carries

Flow carries every API style that runs over HTTP, with the same routing, security, limits, caching and metrics for all of them.

| Traffic | Flow today | Read |
|---|---|---|
| REST and other HTTP APIs | ✅ The default | [REST](#rest) |
| GraphQL | ✅ Works, no special settings | [GraphQL](#graphql) |
| JSON-RPC | ✅ Works, no special settings | [JSON-RPC](#json-rpc) |
| gRPC | ✅ With and without TLS, unary and streaming | [gRPC](grpc.md) |
| Server-Sent Events (SSE) | ✅ Works | [Streaming and WebSocket](streaming-and-websocket.md) |
| WebSocket | ⚠️ Passes through, see [Roadmap](../roadmap.md#protocols) | [Streaming and WebSocket](streaming-and-websocket.md) |
| LLM, MCP and agent traffic | ✅ Works, as HTTP, SSE and JSON-RPC | [AI gateway](../ai-gateway/README.md) |

Flow reads the method, path, headers and status. It forwards the body unchanged, and does not check it.

## REST

A route to a backend is all it takes:

```kdl
route {
    name "users-api"
    match {
        path-prefix "/api/v1/users"
    }
    allowed-methods "GET" "POST" "PUT" "PATCH" "DELETE"
    allowed-protocols "http" "https" "h1" "h2"
    connectors {
        "users-backend.internal:8080"
    }
}
```

Flow finds the route, checks the method, applies the policies, and streams the answer back. A complete configuration is in [`rest-api-gateway.kdl`](../examples/rest-api-gateway.kdl). [Routing](../configuration/routing.md) and [Policies](../policies/README.md) have the details.

> **Planned:** changing request and response bodies, and checking requests against an OpenAPI schema. See [Roadmap](../roadmap.md#transformation-and-caching).

> **Evaluating:** REST and JSON clients that call gRPC backends through Flow. See [Roadmap](../roadmap.md#protocols).

## GraphQL

Queries and mutations are `POST` requests with a JSON body, so a route for `/graphql` is enough. Subscriptions use SSE or WebSocket: see [Streaming and WebSocket](streaming-and-websocket.md).

## JSON-RPC

Calls are `POST` requests with a JSON body, so a route for their path is enough. Batches pass through unchanged. With several services, select the backend by path or header.

## Which one to use

| For | Use |
|---|---|
| Web APIs | REST or GraphQL, over HTTP/1.1 or HTTP/2 |
| Live updates to clients, GraphQL subscriptions, answers of an AI model | SSE |
| Messages in both directions, such as games and chat | WebSocket |
| Calls between services | gRPC, with TLS if the network is not trusted |
