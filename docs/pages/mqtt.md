---
title: MQTT
nav_order: 2
permalink: /mqtt/
---

# MQTT

RSMP 4 uses [MQTT](https://mqtt.org/) to exchange messages through a broker.
Nodes publish messages to topics. The broker forwards each message to clients
whose subscriptions match its topic.

## Broker

```mermaid
graph LR
    A[Client] --- Broker
    B[Client] --- Broker
    C[Client] --- Broker
    D[Client] --- Broker
```

Any [node](nodes.md) can publish and subscribe. The broker can restrict
access by topic.

## Topic Paths

```
<country>/<organization>/<system>/<node>/<type>/<sxl>/<code>[/<channel>]
```

The first four levels form the **node ID**. All four are required. The
`type` always occupies the fifth level. [Presence](presence.md) ends there.
All other [message types](messages.md) include an SXL and a code.

| Level | Name | Meaning | Example |
|---|---|---|---|
| 1 | `country` | Country | `dk` |
| 2 | `organization` | Organization within the country | `kk` |
| 3 | `system` | System within the organization | `ag` |
| 4 | `node` | Local identifier within the system | `10.02` |
| 5 | `type` | RSMP message type | `command` |
| 6 | `sxl` | Signal Exchange List defining the code | `tlc` |
| 7 | `code` | Code within the SXL for this message type | `plan.set` |
| 8 | `channel` | Channel name, where applicable | `live` |

Each field present in the topic MUST occupy one non-empty topic level. Only `/` separates levels.
Dots in `10.02` and `plan.set` are part of the identifiers.

A single node can use several SXLs. For example, the same controller can
receive a command defined by `tlc` and publish counts defined by `traffic`.

```
dk/kk/ag/10.02/presence                     # controller availability
dk/kk/ag/10.02/command/tlc/plan.set         # set the signal plan
dk/kk/ag/10.02/status/tlc/plan              # current signal plan
dk/kk/ag/10.02/status/traffic/count/hourly  # hourly traffic counts
```

[Components](components.md) are selected in the payload. A component ID or
selector MUST NOT add levels to the topic.

## Subscription Filters

In a subscription filter, `+` matches one level and a final `#` matches
zero or more levels. The fixed positions of `type` and `sxl` let a subscriber
select messages across nodes.

```
dk/kk/#                    # all messages for the organization
dk/kk/ag/10.02/#           # all messages for one node
dk/kk/ag/+/status/#        # all statuses in the system
+/+/+/+/status/tlc/#       # TLC statuses across all systems
+/+/+/+/status/+/+/hourly  # all status channels named hourly
```
