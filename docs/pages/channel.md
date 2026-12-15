---
title: Channel
parent: Messages
nav_order: 6
permalink: /messages/channel/
---

# Channel

A Channel message tells managers whether a service has started or stopped
publishing status data on a channel. A running channel can be quiet while
its values remain unchanged.

```
rsmp4/<country>/<organization>/<system>/<node>/channel/<sxl>/<code>[/<channel>]
```

The SXL, code and optional channel name MUST match the corresponding
[Status topic](status.md#topic-path). Omit the channel level for the main channel.

```
rsmp4/dk/kk/ag/10.02/channel/tlc/groups/live    # live signal group channel
rsmp4/dk/kk/ag/10.02/channel/tlc/groups/hourly  # hourly signal group channel
rsmp4/dk/kk/ag/10.02/channel/tlc/plan           # main channel for the current plan
```

## Payload

```json
{"state": "running"}
```

The payload contains a single required field, `state`. Its value MUST be
`running` or `stopped`.

## MQTT Behavior

- QoS: `1`
- Retain: `true`

[Throttle](throttle.md) controls publication. A broker disconnect alone
MUST NOT change the channel state. Managers can check [Presence](presence.md)
to determine whether the node is online.

## When to Publish

The service MUST publish the state of each channel when it connects, when
it adds the channel and whenever the channel starts or stops. The service
MUST update retained messages as shown below.

| Action | Retained Channel message | Retained Status message |
|---|---|---|
| Start | `{"state": "running"}` | Follow the [Status retention rules](status.md#retention-rules) |
| Stop | `{"state": "stopped"}` | Clear |
| Remove | Clear | Clear |

To clear a retained message, the service MUST publish a zero-byte MQTT
payload with `retain = true` on that topic. When renaming a channel, the
service MUST clear both old topics and publish the state on the new Channel
topic.

## Discovery

A manager can discover a service's channels and their last known states by
subscribing to the service's retained Channel messages.

```
rsmp4/<country>/<organization>/<system>/<node>/channel/#
```

A stopped channel remains discoverable. A manager receiving a zero-byte
Channel payload MUST remove the channel from its list of available channels.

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
