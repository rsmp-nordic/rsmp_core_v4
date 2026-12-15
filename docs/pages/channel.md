---
title: Channel
parent: Messages
nav_order: 6
permalink: /messages/channel/
---

# Channel
The service publishes the effective state and configuration of each channel.

```
rsmp4/<country>/<organization>/<system>/<node>/channel/<sxl>/<code>/<channel>
```

Use the SXL, code and channel from the corresponding [status](status.md)
topic.

```
rsmp4/dk/kk/ag/10.02/channel/tlc/groups/live    # live signal group channel
rsmp4/dk/kk/ag/10.02/channel/tlc/groups/hourly  # hourly signal group channel
rsmp4/dk/kk/ag/10.02/channel/tlc/plan/default    # current plan
```

## Payload

```json
{
  "state": "running",
  "default_on": false,
  "periodic_interval": 60000,
  "event_rate": "on_change",
  "min_interval": 100,
  "batch_interval": 0,
  "history": 300,
  "replay": true
}
```

All fields are required. Intervals are in milliseconds.

| Field | Meaning |
|---|---|
| `state` | `running` or `stopped` |
| `default_on` | Whether the service publishes without manager demand |
| `periodic_interval` | Time between full updates, or zero to disable the timer |
| `event_rate` | `on_change`, `off` or a positive integer interval |
| `min_interval` | Minimum time between event publications, zero disables coalescing |
| `batch_interval` | Time between batch publications, zero disables batching |
| `history` | Maximum number of entries available through Fetch, zero disables history |
| `replay` | Whether automatic replay is enabled |

## MQTT Behavior
- QoS: `1`
- Retain: `true`

Each channel topic keeps the latest known state as a retained message, so
subscribers can recover channel state immediately after subscribing.

Runtime control is performed via [Throttle](throttle.md) messages.

## When to Publish
A node publishes channel state:
- when a channel starts
- when a channel stops
- when any advertised setting changes
- when the node connects (republish current state for all channels)

When removing or renaming a channel, the service MUST clear both old
retained topics (Channel and Status) with zero-byte retained MQTT publications.
A manager receiving an empty Channel payload MUST remove the channel from
discovery. A stopped channel remains discoverable.

## Discovery
Nodes discover available channels by subscribing to retained channel topics:

```
rsmp4/<country>/<organization>/<system>/<node>/channel/#
```

Because channel state messages are retained, a subscriber immediately receives
the latest known state for each channel on connect.

### Subscription Patterns

```
rsmp4/dk/kk/ag/10.02/channel/#             # all channel states from one node
rsmp4/dk/kk/ag/10.02/channel/tlc/groups/#  # all channels for signal group status
rsmp4/+/+/+/+/channel/#                    # all channel states from all nodes
```

## Replay
A channel can be configured to buffer published data locally and replay it on
reconnect, including event data. When replay is enabled, the node
buffers data during outages and publishes it to [Replay](replay.md) topics
after reconnecting.

Replay is off by default. A maximum buffer duration can also be configured to
limit how much data the node retains.

## Batching
A channel can be configured with a **batch interval** to group multiple
updates into a single MQTT message. Instead of publishing each event
immediately, the node accumulates events in memory and publishes them
together as an `entries` array at the configured interval.

Batching reduces per-message MQTT overhead on constrained networks while
preserving the exact timestamp and sequence number of each individual event.

Batching is optional and orthogonal to other channel settings. Channels that
require minimal latency (e.g. live signal groups) should not use batching.
Channels with high event rates on constrained links (e.g. periodic sensor
readings, traffic counts) benefit most from batching.

See [Status](status.md) for payload format details and retention rules
for batched messages.

## Timeout
A channel can be started with an optional timeout. When the timeout expires,
the channel stops automatically and retained data is cleared from the broker.

This is useful for channels that consume significant bandwidth. A consumer that
wants to keep the channel running MUST periodically restart it before the timeout
expires.

See [Throttle](throttle.md) for how to specify a timeout when starting a channel.
