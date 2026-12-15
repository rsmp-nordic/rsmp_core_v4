---
title: Messages
permalink: /messages/
nav_order: 100
has_children: true
has_toc: false
---

# Messages

Each [MQTT topic](mqtt.md#topic-paths) starts with `rsmp4/` followed by a four-level node ID.

```
rsmp4/<country>/<organization>/<system>/<node>/<type>/<sxl>/<code>[/<channel>]
```

`<node-id>` stands for all four identity levels. Square brackets mark the
optional channel level. Omit it for the [main channel](status.md#topic-path)
and include it for named channels.

The last column shows whose [node ID](nodes.md#node-id) appears in the topic.
For example, a manager sends a command using the service's node ID.
The service replies using the manager's node ID.

| Message type | Topic path | Whose node ID? |
|---|---|---|
| [Presence](presence.md) | `rsmp4/<node-id>/presence` | Any node |
| [Status](status.md) | `rsmp4/<node-id>/status/<sxl>/<code>[/<channel>]` | Service |
| [Channel](channel.md) | `rsmp4/<node-id>/channel/<sxl>/<code>[/<channel>]` | Service |
| [Throttle](throttle.md) | `rsmp4/<node-id>/throttle/<sxl>/<code>[/<channel>]` | Service |
| [Replay](replay.md) | `rsmp4/<node-id>/replay/<sxl>/<code>[/<channel>]` | Service |
| [Fetch](fetch.md) | `rsmp4/<node-id>/fetch/<sxl>/<code>[/<channel>]` | Status producer |
| [History](history.md) | `rsmp4/<node-id>/history/<sxl>/<code>[/<channel>]` | Manager |
| [Command](command.md) | `rsmp4/<node-id>/command/<sxl>/<code>` | Service |
| [Result](result.md) | `rsmp4/<node-id>/result/<sxl>/<code>` | Manager |
| [Alarm](alarm.md) | `rsmp4/<node-id>/alarm/<sxl>/<code>` | Service |

The SXL and code identify the same operation in a command and its result.
For status data, the SXL and code identify the status across all related
message types. The channel distinguishes different deliveries of that status.

Fetch and History are optional per channel. A separate
[history service](history-service.md) can answer requests on behalf of the
status producer.

[Component](components.md) identifiers belong in the payload. One message
can carry data for multiple components.

## Payload CBOR Encoding
Message payloads consist of JSON encoded in binary format using [CBOR (Concise Binary Object Representation)](https://cbor.io).

Using CBOR encoding saves space, while still retaining the JSON data model, which is very easy to work with.

CBOR is natively supported in many MQTT tools, making it painless to interact with RMSP 4 messages encoded with CBOR. 
