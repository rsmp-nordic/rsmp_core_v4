---
title: History service
nav_order: 6
permalink: /history-service/
---

# History service

A history service stores status entries and answers [Fetch](fetch.md)
requests with [History](history.md) messages. Support is optional per
channel. A manager can use the same request whether the service runs on
the producing node or on a separate node called a **historian**.

## Where history is stored

The producer MAY keep a local archive, for example to let a manager
retrieve hourly traffic counts after a brief outage. Alternatively, a
dedicated historian can store entries from many producers and serve them
even while a producer is offline.

The producer's [Replay](replay.md) buffer and the history archive have
different lifetimes. Replay covers interruptions in delivery to the broker.
The archive keeps entries available for later requests according to its
retention policy. A producer MAY support Replay without providing history.
A historian can only return entries it has received and stored.

## Example with a dedicated historian

The controller `dk/kk/ag/10.02` publishes hourly counts. The historian
subscribes to the controller's Status and Replay topics and stores the
entries for this channel.

```
rsmp4/dk/kk/ag/10.02/status/traffic/count/hourly  # live counts
rsmp4/dk/kk/ag/10.02/replay/traffic/count/hourly  # buffered counts
```

A manager at `dk/kk/ag/central` requests missing counts. It uses the
controller's node ID in the Fetch topic and its own node ID in the MQTT
Response Topic.

```
rsmp4/dk/kk/ag/10.02/fetch/traffic/count/hourly     # manager sends the request
rsmp4/dk/kk/ag/central/history/traffic/count/hourly  # historian sends the response
```

The historian replies directly to the manager through the broker. The
controller does not handle this request. Moving the archive between the
controller and the historian leaves both topic paths unchanged.

## Responsibilities

For each channel with history enabled, the deployment MUST designate a
single history service to answer Fetch requests. Only that service MAY
respond for the channel. The producer ID, SXL, code and optional channel
name together identify the source of the entries.

The history service MUST preserve each original entry, including its
timestamp, values, full update marker when present, stream and sequence
number. If the same entry arrives through both Status and Replay, the
service MUST return it only once per request.

A service handling a request for a channel with history disabled returns
`unsupported`. If no service handles the request, there may be no reply.
Managers MUST NOT interpret a missing reply as an empty result.
