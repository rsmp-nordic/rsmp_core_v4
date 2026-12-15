---
title: Replay
parent: Messages
nav_order: 8
permalink: /messages/replay/
---

# Replay
When a node reconnects after being offline, it MAY replay buffered status data
it collected while disconnected. Replay data is published to dedicated replay
topics, separate from live status topics.

```
rsmp4/<country>/<organization>/<system>/<node>/replay/<sxl>/<code>[/<channel>]

rsmp4/dk/kk/ag/10.02/replay/tlc/plan              # replay of the main plan channel
rsmp4/dk/kk/ag/10.02/replay/tlc/groups/hourly     # replay of hourly signal group data
rsmp4/dk/kk/ag/10.02/replay/traffic/count/hourly  # replay of hourly traffic data
```

The SXL, code and optional channel name MUST match the corresponding
[Status topic](status.md#topic-path). Omit the channel level for the main channel.

## Purpose

While a node is offline, channels stop publishing to the broker. If the node
buffers status data locally during the outage, it can replay that data to
consumers once reconnected.

Replay operates independently of the optional [history service](history-service.md).
If history is available, a manager that missed the replay can request
the missing entries with [Fetch](fetch.md).

## Channel State During Replay

Channels operate normally during replay. The channel state MUST NOT change to
reflect replay activity. Live status data continues to flow on the normal status
topic path and MAY be interleaved with replay traffic.

## Replay Flow

On reconnect, the node:

1. Publishes `presence: online`.
2. Republishes the [state of each channel](channel.md#when-to-publish)
   and resumes live Status publication only for running channels.
3. Begins replaying buffered data on replay topics in parallel, rate-limited to
   avoid starving live channels.
4. After all buffered data for a channel has been sent, publishes a final replay
   message with `complete: true`. If there is no buffered data to replay, publishes
   `{"entries": [], "complete": true}` immediately.

```
rsmp4/dk/kk/ag/10.02/presence                  →  online
rsmp4/dk/kk/ag/10.02/status/tlc/groups/live    →  (live — seq=151, current state)
rsmp4/dk/kk/ag/10.02/replay/tlc/groups/hourly  →  (buffered t=08:00, seq=101)
rsmp4/dk/kk/ag/10.02/replay/tlc/groups/hourly  →  (buffered t=09:00, seq=102)
rsmp4/dk/kk/ag/10.02/status/tlc/groups/live    →  (live — seq=152, interleaved)
rsmp4/dk/kk/ag/10.02/replay/tlc/groups/hourly  →  (buffered t=10:00, seq=103, complete=true)
```

The live channel and the replay share the same sequence counter. A consumer
that was online before the outage knows the last live `seq` it received
(e.g. 100) and can immediately see where replay fits.

The `complete: true` message signals that the node has finished replaying all
buffered data for that channel. Consumers SHOULD wait for `complete: true` before
deciding whether to send a [Fetch](fetch.md) request to fill any remaining gaps.

## Scope

A channel can be configured to buffer and replay its data, including send-on-change
data, or not. Replay is most appropriate for aggregated or periodic channels
(e.g. hourly traffic counts) where gaps break time-series continuity.
High-frequency send-on-change channels (e.g. signal group changes) SHOULD NOT
be configured for replay — the volume would be prohibitive and consumers
generally do not require complete live history.

## Payload

Replay messages use the same attribute schema as the channel's normal status
messages, with additional metadata fields.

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
      "ts":      "2026-02-19T09:00:00Z",
      "full": true,
      "values":  {"vehicles.sum": 42},
      "seq":     102
    }
  ],
  "complete": true
}
```

Final message with a single entry:

```json
{
  "entries": [
    {
      "stream": "a73f42",
      "ts":      "2026-02-19T08:15:06Z",
      "full": true,
      "values":  {"vehicles.sum": 42},
      "seq":     3
    }
  ],
  "complete": true
}
```

### Empty Replay Payload

When there is no buffered data to replay for a channel, the node MUST still
publish a single message to signal completion:

```json
{"entries": [], "complete": true}
```

### Fields

| Field | Type | Description |
|---|---|---|
| `entries` | array | Array of event objects. MUST be present; MAY be empty. Each entry contains `stream`, `ts`, `values`, and `seq`. Full entries also include `full`. |
| `ts` | ISO 8601 timestamp | Original recording time on the device |
| `full` | boolean | `true` on full updates. Omitted on partial updates. |
| `values` | object | Status attributes, identical in schema to live channel output |
| `stream` | string | Identifier of the original [status stream](status.md#stream-and-sequence) |
| `seq` | integer | Original sequence number from the status channel — continuous with live messages |
| `complete` | boolean | `true` on the final message in the replay sequence. False on earlier messages. |
| `beginning` | boolean | `true` on the first message if the first entry sent is the oldest entry in the node's buffer — there is no earlier data (optional, included only when true) |

`complete` and `beginning` apply to the message as a whole, not to individual entries.

Consumers MUST use `ts` to position replay messages in the correct place in
the time series, not the MQTT message arrival time.

Consumers MAY detect dropped replay messages by checking for gaps in `seq`.

## Interrupted Replay

If a node goes offline again during replay, the replay is abandoned without
sending `complete: true`. On the next reconnect the node resumes replay from
where it left off — it MUST NOT re-send messages it has already replayed.
Sequence numbers continue forward uninterrupted.

## MQTT Behavior

- QoS: `1`
- Retain: `false`

## Subscribing

Consumers subscribe to replay topics the same way as status topics:

```
rsmp4/dk/kk/ag/10.02/replay/#           # all replay data from this node
rsmp4/+/+/+/+/replay/tlc/groups/hourly  # hourly signal group replay from any node
```

## Rate Limiting

A node MUST rate-limit replay publishing. Replay rate is a per-channel
configuration setting. Rate limiting prevents replay traffic from delaying
live channel publications.
