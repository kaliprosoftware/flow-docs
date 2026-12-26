> **Control plane:** [Overview](README.md) • [Configuration](configuration.md) • [Request counts](request-counts.md) • [API](api.md)

# Request counts

A Flow that is [connected to a control plane](README.md#set-it-up) counts every request once and reports the totals about every 10 seconds. The Request counts page shows them per hour or day, for all data plane groups or one.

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

## Inside streams

For long-lived traffic, one request says little. Flow therefore also counts what passes through:

| Traffic | Counted |
|---|---|
| WebSocket | New connections, messages in each direction, open time |
| gRPC, on [routes that declare it](../traffic/non-rest.md) | Calls, messages in each direction, streaming calls and their open time |
| Server-Sent Events | New streams, events, open time. Events in compressed streams are not counted. |

These numbers describe part of the requests and are not added to the total. The page shows the open time as **Open on average**: how many connections or streams were open at the same time.

## Reading the page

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
