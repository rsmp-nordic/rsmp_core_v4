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

The SXL, code and optional channel name MUST match the corresponding
[Status topic](status.md#topic-path). Omit the channel level for the main channel.

```
rsmp4/dk/kk/ag/10.02/throttle/tlc/groups/live    # live signal group channel
rsmp4/dk/kk/ag/10.02/throttle/traffic/volume/5s  # five-second traffic channel
rsmp4/dk/kk/ag/10.02/throttle/tlc/plan           # main channel for the current plan
```

## Leases

A manager requests publication by acquiring a lease on a shared channel.
It MUST choose a unique, unpredictable, non-empty string for each new lease.
The service scopes the lease to the addressed channel.

```json
{"action": "start", "lease": "ac6e2fc419ca471d858857c88ccdd423", "timeout": 60}
```

The manager renews by repeating `start` with the same lease before expiry.
The service MUST replace the expiry with the receipt time plus `timeout`
(positive integer seconds, maximum 86400). Renewing or adding a lease to a
running channel MUST preserve the stream, counter, timers and pending data.

To release its own lease early, the manager sends the following payload.

```json
{"action": "stop", "lease": "ac6e2fc419ca471d858857c88ccdd423"}
```

The service MUST ignore malformed requests. Releasing an unknown or expired
lease has no effect. Managers MUST renew after a service restart if demand
continues.

## MQTT Behavior
- QoS: `1`
- Retain: `false`

A change of effective state triggers a retained [Channel](channel.md) update. Only the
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

Releasing or expiring a lease MUST leave other leases intact. A channel
configured with `default_on` continues publishing. An on-demand channel MUST
stop when its last lease expires or is released. The service MUST stop
publishing, clear retained Status with a zero-byte MQTT payload, and retain
the `stopped` Channel message. Buffered history remains available.

When a node connects, it MUST republish the current channel state for all
configured channels to the corresponding `channel` topics, so
subscribers can recover state immediately from retained messages.
