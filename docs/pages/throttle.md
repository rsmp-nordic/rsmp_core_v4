---
title: Throttle
parent: Messages
nav_order: 7
permalink: /messages/throttle/
---

# Throttle

An authorised manager uses Throttle to start or stop publication on a
channel. This administrative action affects all managers subscribed to
the channel. Each manager controls its own reception through MQTT
subscriptions.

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

## Payload

The payload contains a single required field, `action`. Its value MUST be
`start` or `stop`. The service MUST ignore malformed requests.

```json
{"action": "start"}
```

```json
{"action": "stop"}
```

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

The service MUST apply the requested state until another action changes it
or the service restarts. Starting a running channel or stopping a stopped
channel MUST have no effect.

A running channel publishes according to its configuration, even when
there are no subscribers.

```mermaid
graph TD
A[Service] -->|rsmp4/dk/kk/ag/10.02/status/tlc/groups/live| Broker
```

Managers subscribe to the Status topic to receive the published data.

```mermaid
graph TD
A[Service] -->|rsmp4/dk/kk/ag/10.02/status/tlc/groups/live| Broker
Broker -->|rsmp4/dk/kk/ag/10.02/status/tlc/groups/live| B[Manager]
```

On `stop`, the service MUST stop publishing Status, clear the retained
Status message and retain the `stopped` [Channel](channel.md) state.
Existing MQTT subscriptions remain in place. Starting or stopping a
channel MUST preserve its stream, sequence counter and buffered history.

A broker disconnect or reconnect MUST preserve the channel state. On
reconnect, the service MUST republish the state of every configured channel.
On service restart, each channel returns to its configured
[default state](status.md#default-state).
