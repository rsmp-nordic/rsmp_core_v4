---
title: Fetch
parent: Messages
nav_order: 9
permalink: /messages/fetch/
---

# Fetch

A manager sends a Fetch request to retrieve entries for a time or sequence
range. Levels 2–5 identify the producer of the status data. The optional
[history service](history-service.md) replies with [History](history.md)
messages on the Response Topic supplied by the manager.

```
rsmp4/<country>/<organization>/<system>/<node>/fetch/<sxl>/<code>[/<channel>]
```

The SXL, code and optional channel name MUST match the corresponding
[Status topic](status.md#topic-path). Omit the channel level for the main channel.

```
rsmp4/dk/kk/ag/10.02/fetch/tlc/groups/hourly     # hourly signal group data
rsmp4/dk/kk/ag/10.02/fetch/tlc/plan              # main channel for the current plan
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
  and the same SXL, code and optional channel name as the fetch.
- The requesting node MUST set **Correlation Data** to a unique identifier for the
  request. The responding node MUST echo this value in every history message it publishes
  in response.
- The service MUST ignore requests with missing or empty Correlation Data
  or a malformed Response Topic. It MUST verify the `rsmp4/` prefix, four
  node levels, `history` type and exact SXL and code match. The channel name
  MUST match on both topics or be absent from both.
- Each request MUST have an independent response, even for overlapping
  ranges. The service MUST use that request's Response Topic and Correlation
  Data for every part of its response.

| Property | Value |
|---|---|
| QoS | `1` |
| Retain | `false` |
| Response Topic | `rsmp4/dk/kk/ag/central/history/traffic/count/hourly` for the hourly traffic count example |
| Correlation Data | Set by the requesting node |

## Payload

The manager MUST select one range. The lower bound is inclusive and the
upper bound exclusive. The service selects from the archive as it exists
when it accepts the request. The lower bound MUST precede the upper bound.

### Time range

```json
{"from": "2026-02-19T08:00:00Z", "to": "2026-02-19T10:00:00Z", "baseline": true}
```

Select entries by their original `ts`. Timestamps MUST be ISO 8601 strings
with a UTC offset. Either bound may be omitted to reach the corresponding
edge of the archive. At least one bound is required.

### Sequence range

```json
{"stream": "a73f42", "from_seq": 101, "to_seq": 105}
```

All three fields are required. Both bounds MUST be positive integers.
This example retrieves entries 101 through 104 of the specified stream.

### Baseline

With either range the manager MAY set `baseline` (boolean, default false).
If the first matching entry is partial and `baseline` is true, the service
MUST prepend the nearest preceding full entry and all intervening entries
of that stream. If unavailable, return the matching entries and report
`baseline_unavailable`. An empty selection stays empty.

## Stopped Channels

A manager can fetch archived entries for a stopped channel. The request
does not start publication.

## Fetch subscriptions

The history service MUST subscribe to the Fetch topics it handles. A
service responsible for all channels of a producer can use a single filter.

```
rsmp4/<country>/<organization>/<system>/<node>/fetch/#
```

A dedicated historian uses the producer's node ID in this filter. A
producer that delegates all history requests or provides no history
service has no obligation to subscribe to Fetch topics.

## Relationship to Replay

Fetch and replay are complementary:

| | Replay | Fetch |
|---|---|---|
| Initiated by | Producer | Consumer |
| Triggered | Automatically on reconnect | Explicitly by the requesting node |
| Recipients | Subscribers to the replay topic | Requesting node |
| Use case | Fill gap after producer outage | Fill gap after consumer outage or data loss |
