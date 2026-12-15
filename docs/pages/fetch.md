---
title: Fetch
parent: Messages
nav_order: 9
permalink: /messages/fetch/
---

# Fetch

A node sends a fetch request to retrieve status data for a specific time
range. Levels 2–5 identify the node handling the request.
It replies with [History](history.md) messages on the Response Topic
supplied by the requesting node.

```
rsmp4/<country>/<organization>/<system>/<node>/fetch/<sxl>/<code>[/<channel>]
```

The SXL, code and optional channel MUST match the corresponding [status](status.md)
topic. If that topic omits the channel, the fetch MUST also omit it.

```
rsmp4/dk/kk/ag/10.02/fetch/tlc/groups/hourly     # hourly signal group data
rsmp4/dk/kk/ag/10.02/fetch/tlc/plan              # current plan, channel omitted
rsmp4/dk/kk/ag/10.02/fetch/traffic/count/hourly  # hourly traffic counts
```

## Purpose

A node can fetch data it missed, for example while disconnected from the
broker. [Replay](replay.md) delivers buffered data to subscribers when the
producer reconnects. A fetch directs the response to the requesting node.

## MQTT Properties

Fetch uses MQTT 5 Request/Response:

- The requesting node MUST set the **Response Topic** to
  `rsmp4/<node-id>/history/<sxl>/<code>[/<channel>]` using its own node ID
  and the same SXL, code and optional channel as the fetch.
- The requesting node MUST set **Correlation Data** to a unique identifier for the
  request. The responding node MUST echo this value in every history message it publishes
  in response.
- The responding node MUST ignore a fetch if the Response Topic lacks the
  `rsmp4/` prefix. Otherwise it uses the supplied topic verbatim.

| Property | Value |
|---|---|
| QoS | `1` |
| Retain | `false` |
| Response Topic | `rsmp4/dk/kk/ag/central/history/traffic/count/hourly` for the hourly traffic count example |
| Correlation Data | Set by the requesting node |

## Payload

Timestamps MUST be encoded as ISO 8601 strings.

```json
{
  "from": "2026-02-19T08:00:00Z",
  "to":   "2026-02-19T10:00:00Z"
}
```

| Field | Type | Description |
|---|---|---|
| `from` | ISO 8601 timestamp | Start of requested time range (inclusive) |
| `to` | ISO 8601 timestamp | End of requested time range (exclusive) |

## Fetching Event Updates

If no periodic update occurred in the requested time window, the response
may contain only event updates. The responding node returns the data in its
buffer for that window. The requesting node can fetch earlier data if it
needs a periodic update to establish a baseline.

## Stopped Channels

Fetch requests are valid even if the target channel is currently in a `stopped` state. The node will return any buffered data that falls within the requested time range.

## Node Subscription

Nodes MUST subscribe to their own fetch topic on connect:

```
rsmp4/<country>/<organization>/<system>/<node>/fetch/#
```

## Relationship to Replay

Fetch and replay are complementary:

| | Replay | Fetch |
|---|---|---|
| Initiated by | Producer | Consumer |
| Triggered | Automatically on reconnect | Explicitly by the requesting node |
| Recipients | Subscribers to the replay topic | Requesting node |
| Use case | Fill gap after producer outage | Fill gap after consumer outage or data loss |
