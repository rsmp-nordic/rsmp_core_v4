---
title: History
parent: Messages
nav_order: 10
permalink: /messages/history/
---

# History

The optional [history service](history-service.md) replies to a
[Fetch](fetch.md) request on the MQTT Response Topic supplied by the
manager. Levels 2–5 identify the requesting manager.

```
rsmp4/<country>/<organization>/<system>/<node>/history/<sxl>/<code>[/<channel>]

rsmp4/dk/kk/ag/central/history/tlc/groups/hourly     # hourly signal group data
rsmp4/dk/kk/ag/central/history/tlc/plan              # main channel for the current plan
rsmp4/dk/kk/ag/central/history/traffic/count/hourly  # hourly traffic counts
```

The History topic MUST use the same SXL, code and optional channel name as
the Fetch topic. Both topics MUST omit the channel level for the main channel.
The service validates the Response Topic as specified in [Fetch](fetch.md#mqtt-properties).

## MQTT Properties

| Property | Value |
|---|---|
| QoS | `1` |
| Retain | `false` |
| Correlation Data | MUST echo the value from the fetch request |

## Payload

History messages use the same attribute schema as the channel's normal status
messages, with additional metadata fields.
Timestamps MUST be encoded as ISO 8601 strings.

Each MQTT message carries an `entries` array containing zero or more events.
The array MUST always be present; it MAY be empty.

```json
{
  "entries": [
    {
      "stream": "a73f42",
      "ts":      "2026-02-19T08:00:00Z",
      "full": true,
      "values":  {"vehicles.sum": 42},
      "seq":     101
    },
    {
      "stream": "a73f42",
      "ts":      "2026-02-19T08:00:05Z",
      "full": true,
      "values":  {"vehicles.sum": 42},
      "seq":     102
    }
  ],
  "complete": false
}
```

### Fields

| Field | Type | Description |
|---|---|---|
| `entries` | array | Array of event objects. MUST be present; MAY be empty. Each entry contains `stream`, `ts`, `values`, and `seq`. Full entries also include `full`. |
| `ts` | ISO 8601 timestamp | Original recording time on the device |
| `full` | boolean | `true` on full updates. Omitted on partial updates. |
| `values` | object | Status attributes, identical in schema to live channel output |
| `stream` | string | Identifier of the original [status stream](status.md#stream-and-sequence) |
| `seq` | integer | Original sequence number from the status channel |
| `complete` | boolean | `true` on the final message in the response |
| `beginning` | boolean | `true` on the first message if the first entry sent is the oldest entry in the archive — there is no earlier data (optional, included only when true) |
| `end` | boolean | `true` on the final message if the last entry sent is the newest entry in the archive — there is no later data (optional, included only when true) |

`complete`, `beginning`, and `end` apply to the message as a whole, not to individual entries.

`seq` uses the same counter as live and replay messages for the same channel,
allowing the requesting node to locate each entry in the data series.

Consumers MUST use `ts` to position history messages in the time series, not
the MQTT message arrival time.

## Completion and availability

The service MUST return selected entries in recording order and finish
each request independently with exactly one `complete: true` message.
Earlier messages carry `complete: false`. Completion means the response
has ended. The final message MUST include a `result` string.

| Result | Meaning |
|---|---|
| `ok` | Selection succeeded, possibly with zero entries |
| `expired` | The range reaches evicted data or a stream no longer available. Return any available entries |
| `baseline_unavailable` | The requested baseline is missing. This takes precedence over `expired` |
| `unsupported` | History is disabled for this channel |
| `unknown_channel` | No such channel exists |
| `invalid` | Invalid range or payload |
| `error` | The service could not complete the request |

## Empty Response

If the history service has no entries to return, it MUST send a single
message with `complete: true`, an empty `entries` array and the applicable
`result`. A successful request for an interval with no entries looks like this.

```json
{
  "entries": [],
  "complete": true,
  "result": "ok"
}
```

## Subscription

The requesting node MUST subscribe to its own history topic before issuing any
fetch requests:

```
rsmp4/<country>/<organization>/<system>/<node>/history/#
```

Correlation Data ties each history message back to the originating fetch,
so the requesting node can distinguish concurrent requests for the same channel.
