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
rsmp4/<country>/<organization>/<system>/<node>/<type>/<sxl>/<code>[/<channel>]
```

Every RSMP 4 topic MUST start with the literal `rsmp4/` prefix. It identifies
the [major version](versioning.md) of RSMP Core. Levels 2–5 form the **node ID**.
All four are required. The message type occupies level 6.
[Presence](presence.md) ends there.
All other [message types](messages.md) include an SXL and a code.
Status, Channel, Throttle, Replay, Fetch and History MUST also include a
channel name. All other types MUST omit it.

| Level | Name | Meaning | Example |
|---|---|---|---|
| 1 | `rsmp4` | Protocol and major version | `rsmp4` |
| 2 | `country` | Country | `dk` |
| 3 | `organization` | Organization within the country | `kk` |
| 4 | `system` | System within the organization | `ag` |
| 5 | `node` | Local identifier within the system | `10.02` |
| 6 | `type` | RSMP message type | `command` |
| 7 | `sxl` | Signal Exchange List defining the code | `tlc` |
| 8 | `code` | Code within the SXL for this message type | `plan.set` |
| 9 | `channel` | Channel name, where applicable | `live` |

Each field present in the topic MUST occupy one non-empty topic level. Only `/` separates levels.
Dots in `10.02` and `plan.set` are part of the identifiers.

A single node can use several SXLs. For example, the same controller can
receive a command defined by `tlc` and publish counts defined by `traffic`.

```
rsmp4/dk/kk/ag/10.02/presence                     # controller availability
rsmp4/dk/kk/ag/10.02/command/tlc/plan.set         # set the signal plan
rsmp4/dk/kk/ag/10.02/status/tlc/plan/default       # current signal plan
rsmp4/dk/kk/ag/10.02/status/traffic/count/hourly  # hourly traffic counts
```

[Components](components.md) are selected in the payload. A component ID or
selector MUST NOT add levels to the topic.

## Subscription Filters

In a subscription filter, `+` matches one level and a final `#` matches
zero or more levels. The fixed positions of `type` and `sxl` let a subscriber
select messages across nodes.

```
rsmp4/#                          # all RSMP 4 messages
rsmp4/dk/kk/#                    # all messages for the organization
rsmp4/dk/kk/ag/10.02/#           # all messages for one node
rsmp4/dk/kk/ag/+/status/#        # all statuses in the system
rsmp4/+/+/+/+/status/tlc/#       # TLC statuses across all systems
rsmp4/+/+/+/+/status/+/+/hourly  # all status channels named hourly
```
