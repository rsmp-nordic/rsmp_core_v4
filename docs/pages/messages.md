---
title: Messages
permalink: /messages/
nav_order: 100
has_children: true
has_toc: false
---

# Messages

Every [MQTT topic](mqtt.md#topic-paths) starts with a four-level node ID.

```
<country>/<organization>/<system>/<node>/<type>/<sxl>/<code>[/<channel>]
```

`<node-id>` stands for all four identity levels. Square brackets mark an
optional level. The last column shows whose [node ID](nodes.md#node-id)
appears in the topic. For example, a manager sends a command using the
service's node ID. The service replies using the manager's node ID.

| Message type | Topic path | Whose node ID? |
|---|---|---|
| [Presence](presence.md) | `<node-id>/presence` | Any node |
| [Status](status.md) | `<node-id>/status/<sxl>/<code>[/<channel>]` | Service |
| [Channel](channel.md) | `<node-id>/channel/<sxl>/<code>[/<channel>]` | Service |
| [Throttle](throttle.md) | `<node-id>/throttle/<sxl>/<code>[/<channel>]` | Service |
| [Replay](replay.md) | `<node-id>/replay/<sxl>/<code>/<channel>` | Service |
| [Fetch](fetch.md) | `<node-id>/fetch/<sxl>/<code>[/<channel>]` | Service |
| [History](history.md) | `<node-id>/history/<sxl>/<code>[/<channel>]` | Manager |
| [Command](command.md) | `<node-id>/command/<sxl>/<code>` | Service |
| [Result](result.md) | `<node-id>/result/<sxl>/<code>` | Manager |
| [Alarm](alarm.md) | `<node-id>/alarm/<sxl>/<code>` | Service |

The SXL and code identify the same operation in a command and its result.
For status data, the SXL and code identify the status across all related
message types. The channel distinguishes different deliveries of that status.

[Component](components.md) identifiers belong in the payload. One message
can carry data for multiple components.

## Payload CBOR Encoding
Message payloads consist of JSON encoded in binary format using [CBOR (Concise Binary Object Representation)](https://cbor.io).

Using CBOR encoding saves space, while still retaining the JSON data model, which is very easy to work with.

CBOR is natively supported in many MQTT tools, making it painless to interact with RMSP 4 messages encoded with CBOR. 
