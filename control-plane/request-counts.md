> **Control plane:** [Overview](README.md) • [Connect a data plane](connect-a-data-plane.md) • [Replace a group key](replace-a-group-key.md) • [Check a configuration](check-a-configuration.md) • [Configuration](configuration.md) • [Request counts](request-counts.md) • [API](api.md)

# Request counts

A Flow that is [connected to a control plane](connect-a-data-plane.md) counts every request once and reports the totals about every 10 seconds. The Request counts page shows them per hour or day, for all data plane groups or one.

Request counts are kept in memory. After a restart of the control plane, counting starts again with the current hour. The page says since when it has been counting.

> **Planned:** storing request counts in a database, so that they are kept across restarts. See [Roadmap](../roadmap.md#control-plane).

## The six kinds

Every request is exactly one of these. The total is all six together.

| Kind | Meaning |
|---|---|
| Answered by a backend | A backend answered, with any status, so its own errors are here too |
| Answered from the cache | Flow had the answer in its [cache](../policies/cache-response.md) |
| Answered by Flow | Flow gave an answer from its configuration, such as a [redirect](../policies/redirect.md) |
| Refused by Flow | For example by a rate limit, a token check or an IP rule, or because no route matched |
| Failed | Flow could not reach the backend, or the backend gave no answer |
| Client left | The client closed the connection before the answer started |

A request that a backend answers is counted when the answer starts, so a long stream is counted when it opens.

## Streaming counts

A WebSocket connection that stays open all day is one request, and so is an AI answer that arrives in hundreds of parts. To show how much passes through them, Flow also counts inside WebSocket, gRPC and Server-Sent Events (SSE). The numbers are under **Inside streams** on the Request counts page:

<p align="center"><img src="../images/control-plane-streams.png" alt="The Inside streams part of the Request counts page, with sample data: WebSocket, gRPC and SSE next to each other, each with a chart per day, how many were opened, how many were open on average, and the messages or events" width="800" /></p>

| Traffic | On the page | What is counted |
|---|---|---|
| **WebSocket** | New connections | Connections that a backend accepted |
| | Messages from backends, from clients | Each message once, also when it is sent in several parts. Pings and other control frames are not counted. |
| **gRPC**, on [routes that declare it](../data-plane/grpc.md) | Calls | Every call that a backend answered |
| | Streaming calls | Calls with at least two messages in one direction |
| | Messages from backends, from clients | The messages of all calls |
| **SSE** | New streams | Answers with the content type `text/event-stream` |
| | Events | Events with data. Comments that keep a connection open are not counted, nor are events in compressed streams. |

These numbers describe part of the requests and are not added to the total: each connection, call or stream is already one request there. Traffic that had none in the period is left out.

### How long streams stay open

**Open on average** is how many connections or streams were open at the same time. For gRPC it is **Streaming on average**, and it counts a streaming call from its second message. Below it is how long each one lasted.

For example, 3 connections that are each open for 8 hours add up to 24 hours. Over one day, that is 1 open on average, each for about 8 h.

| You see | It can mean |
|---|---|
| Many new connections, each open for a much shorter time than before | Clients keep losing the connection and reconnecting. Check the [timeouts](../configuration/routes.md#choosing-timeouts-by-traffic-type). |
| Open on average grows from day to day | More clients stay connected, so each Flow holds more connections. |
| Events grow faster than new streams | Each stream carries more events, for example because AI answers have become longer |

A stream is counted in the hour it opens. Its messages, events and open time are counted in the hours they happen, so a long stream shows up while it is still running.

## Reading the page

<p align="center"><img src="../images/control-plane-request-counts.png" alt="The Request counts page of the Flow control plane, with sample data: the total for the last 7 days, the six kinds of requests, and a chart per day" width="900" /></p>

- **Period:** today per hour, the last 7 days, this month or last month. Select a day in the chart to see its hours.
- **Change:** compared with the period before, up to the same hour. Today is compared with the same weekday a week earlier. No change is shown when the earlier period has no complete counts, or fewer than 100.
- **Where:** a table of the data plane groups, or of the data planes in one. Orange marks one where a much larger share is refused or fails than in the others.
- **Download as CSV:** the numbers behind each chart.
- **Links:** the address holds the period, the group and the kind, so a link shows the same view.

Days and hours follow the time zone of the server each Flow runs on.

## When counts can be missing

The page says when the real total can be higher, and names the data planes.

| What happened | Effect on the counts |
|---|---|
| The control plane is stopped or cannot be reached | Nothing is lost while Flow keeps running. It keeps the counts and sends them when it connects again. |
| Flow stops while it cannot reach the control plane | The counts it had not sent are lost |
| Flow crashes | The counts since its last report are lost |
| A data plane runs a Flow version that does not count | Its requests are not in the total |
