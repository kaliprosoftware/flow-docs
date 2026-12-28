> **Control plane:** [Overview](README.md) • [Connect a data plane](connect-a-data-plane.md) • [Replace a group key](replace-a-group-key.md) • [Check a configuration](check-a-configuration.md) • [Configuration](configuration.md) • [Request counts](request-counts.md) • [API](api.md)

# Control plane API

In JSON. It only reads and checks, and changes nothing. Turn it on with the [`api` block](configuration.md#api-and-ui). All times that end in `_unix_secs` are seconds since 1970-01-01 UTC.

## `GET /api/groups`

Every data plane group with its data planes.

```bash
curl https://localhost:9444/api/groups
```

```json
{
  "groups": [
    {
      "name": "acme-production",
      "instances": [
        {
          "id": "3f9a11c2-7d1e-4c55-9a0b-0d6c2f1e8b47",
          "state": "connected",
          "hostname": "gateway-1.eu.example.com",
          "flow_version": "0.3.0",
          "license_id": "license-1",
          "started_at_unix_secs": 1798070400,
          "last_seen_unix_secs": 1798074000
        }
      ]
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `state` | `connected`, `lost` or `stopped`. See [States of a data plane](README.md#states-of-a-data-plane). |
| `id` | New each time Flow starts |
| `license_id` | The license it runs with. Empty for a Flow version that does not send it. |
| `started_at_unix_secs` | From the clock of Flow's server |
| `last_seen_unix_secs` | The last report, from the control plane's clock |

A group without data planes has an empty list.

## `GET /api/usage`

[Request counts](request-counts.md) per data plane group.

```bash
curl "https://localhost:9444/api/usage?from=2026-12-19&to=2026-12-25&compare=2026-12-12&step=day"
```

| Parameter | Meaning | If left out |
|---|---|---|
| `from`, `to` | First and last day, both included, such as `2026-12-25` | All days |
| `step` | `hour` or `day`, for `points` | `day` |
| `group` | Only this data plane group, with the numbers of each data plane in `instances` | All groups, without `instances` |
| `compare` | First day of an earlier period, for `compared`. Needs `from`. | No comparison |

The answer has `storage` (`memory`), `counting_since_unix_secs`, and one entry in `groups` for each group:

| Field | Meaning |
|---|---|
| `total` | Every request, the sum of `kinds` |
| `kinds` | `backend`, `cache`, `flow`, `refused`, `failed` and `left`: [the six kinds](request-counts.md#the-six-kinds), in the same order |
| `websocket` | `connections`, `client_messages`, `backend_messages`, `connection_seconds` |
| `grpc` | `calls`, `client_messages`, `backend_messages`, `streaming_calls`, `streaming_seconds` |
| `sse` | `streams`, `events`, `stream_seconds`. For all three, see [Streaming counts](request-counts.md#streaming-counts). |
| `seconds` | How much of the period has passed since counting began. Open time divided by it is how many were open on average. |
| `points` | The same numbers per hour or day, each with `start`, `finished` and its own `seconds`. Those without counts are left out. |
| `compared` | `current` and `previous`: the numbers of the period and of the earlier one, for the days that both have and up to the same hour. An hour that is not finished is in neither. |
| `not_reporting` | Data planes in the list whose Flow version does not send counts |
| `possibly_missing` | Data planes that were lost and have not come back, with `since_unix_secs` |
| `instances` | With `group`: the numbers of each data plane, and in `gaps` when contact was lost and when it came back |

Days and hours are in the local time of each data plane.

## `POST /api/check`

[Checks a Flow configuration](check-a-configuration.md). Send the text of the file, up to 1 MB:

```bash
curl -H "Content-Type: application/kdl" --data-binary @flow.kdl https://localhost:9444/api/check
```

```json
{
  "valid_kdl": true,
  "problems": [
    {
      "severity": "error",
      "line": 13,
      "message": "'htp' is not a valid protocol. Use: http, https, h1, h2, grpc, grpcs"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `valid_kdl` | If `false`, the text is not valid KDL, and `problems` has only that mistake |
| `problems` | Empty if no mistakes were found |
| `severity` | `error` (Flow does not start), `warning` or `note` |
| `line` | The first line is 1. Left out if it is not known. |
| `help` | How to find the mistake. Left out if there is nothing to add. |

A file with mistakes is answered with `200` too, so look at `problems`.

## Errors

| Status | Meaning |
|---|---|
| `400` | A parameter is unknown or has a wrong value, or the configuration is not UTF-8 text. The text says which. |
| `403` | The address in the request is not `localhost`, `127.0.0.1` or `[::1]` |
| `404` | The data plane group does not exist |
| `413` | The configuration is larger than 1 MB |
| `415` | The `Content-Type` is not `application/kdl` |
