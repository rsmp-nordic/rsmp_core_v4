---
title: Throttle
parent: Messages
nav_order: 7
permalink: /messages/throttle/
---

# Throttle
Throttle messages control channel runtime state (start/stop) for a specific
channel on a node.

```
rsmp4/<country>/<organization>/<system>/<node>/throttle/<sxl>/<code>[/<channel>]
```

Use the SXL, code and optional channel from the corresponding [status](status.md)
topic.

```
rsmp4/dk/kk/ag/10.02/throttle/tlc/groups/live    # live signal group channel
rsmp4/dk/kk/ag/10.02/throttle/traffic/volume/5s  # five-second traffic channel
rsmp4/dk/kk/ag/10.02/throttle/tlc/plan           # current plan, channel omitted
```

Payload:

```json
{"action": "start" | "stop"}
```

Rules:
- The payload MUST include the key `action`.
- `action` MUST be one of: `start`, `stop`.

## MQTT Behavior
- QoS: `1`
- Retain: `false`

A throttle command triggers a [channel state update](channel.md). Only the
message type changes between these topics.

```
rsmp4/dk/kk/ag/10.02/throttle/tlc/groups/live  # request to start or stop
rsmp4/dk/kk/ag/10.02/channel/tlc/groups/live   # resulting channel state
```

## Behavior

To receive status data, the channel must be running and the consumer must be
subscribed to the associated status topic path.

Starting a channel causes the node to begin publishing data to the broker,
even if no consumers are yet subscribed:

```mermaid
graph TD
A[Service] -->|rsmp4/dk/kk/ag/10.02/status/tlc/groups/live| Broker
```

Consumers subscribe to the status topic path to receive data from the broker:

```mermaid
graph TD
A[Service] -->|rsmp4/dk/kk/ag/10.02/status/tlc/groups/live| Broker
Broker -->|rsmp4/dk/kk/ag/10.02/status/tlc/groups/live| B[Manager]
```

Stopping a channel causes the node to stop publishing. Consumers will no longer
receive data even if they remain subscribed. The node publishes an empty retained
message to clear stale data from the broker.

When a node connects, it MUST republish the current channel state for all
configured channels to the corresponding `channel` topics, so
subscribers can recover state immediately from retained messages.
