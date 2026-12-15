---
title: Status
parent: Messages
nav_order: 1
permalink: /messages/status/
---

# Status
A node sends status messages to inform consumers about changes.

Each status MUST have at least one channel. It MAY have any number of
**named channels** and at most one **main channel**.

A channel defines how the node delivers a status. Its configuration includes the following settings.

- **SXL and code** identify the status, e.g. SXL `tlc` and code `groups`.
- **Attributes**: which attributes to include, and their type (Send on Change or Send Along) and aggregation (sum, min, max, average, etc.)
- **Periodic interval**: interval for periodic updates
- **Event rate**: how event updates are triggered (on change, or at an interval)
- **Min interval**: minimum time between consecutive event publications
- **Batch interval**: optional interval for grouping multiple updates into a single message
- **Default state**: whether the channel starts automatically (on/off)
- **QoS**: MQTT quality of service level
- **Leases**: manager demand keeps on-demand channels running until release or expiry

If all channels for a status are stopped, the service publishes no data for that status.

A status is not required to have any channel that defaults to on. Some data like high-frequency signal groups may default to off and only be published when explicitly started by a consumer.

```mermaid
graph TD
A[Service]-->|rsmp4/dk/kk/ag/10.02/status/tlc/groups/live| Broker
A[Service] -->|rsmp4/dk/kk/ag/10.02/status/traffic/count/hourly| Broker
Broker-->|rsmp4/dk/kk/ag/10.02/status/tlc/groups/live| B[Manager A]
Broker-->|rsmp4/dk/kk/ag/10.02/status/traffic/count/hourly| B[Manager A]
Broker -->|rsmp4/dk/kk/ag/10.02/status/tlc/groups/live| C[Manager B]
Broker -->|rsmp4/dk/kk/ag/10.02/status/traffic/count/hourly| D[Manager C]
```

Multiple consumers benefit from the same published data without additional load on the device, thanks to MQTT's pub/sub fan-out.

## Topic Path

```
rsmp4/<country>/<organization>/<system>/<node>/status/<sxl>/<code>[/<channel>]
```

The main channel is unnamed. Its topic MUST end at the code. Each named
channel MUST append its name as one level after the code. Names MUST be
unique within a status.

For a given node ID and message type, each channel MUST have exactly one topic path.
Omitting the channel level always selects the main channel. If there is no
main channel, the service MUST NOT substitute a named channel.

Channel, Throttle, Replay, Fetch and History MUST use the same SXL, code
and optional channel name as Status.

```
rsmp4/dk/kk/ag/10.02/status/tlc/groups/live       # live signal group status
rsmp4/dk/kk/ag/10.02/status/tlc/groups/hourly     # hourly signal group status
rsmp4/dk/kk/ag/10.02/status/tlc/plan              # main channel for the current plan
rsmp4/dk/kk/ag/10.02/status/tlc/plan/hourly       # hourly plan data
rsmp4/dk/kk/ag/10.02/status/traffic/count/hourly  # hourly traffic counts
```

Adding a named channel leaves the main channel's topic unchanged. Giving
the main channel a name moves it to a new topic. The service MUST clear the
[old retained messages](channel.md#when-to-publish). Managers using exact
subscriptions must subscribe to the new topic to keep receiving updates.

### Subscription Patterns

```
rsmp4/dk/kk/ag/10.02/status/tlc/+         # main channels for all TLC statuses
rsmp4/dk/kk/ag/10.02/status/tlc/+/+       # named channels for all TLC statuses
rsmp4/dk/kk/ag/10.02/status/tlc/plan/#    # all plan channels, including the main channel
rsmp4/dk/kk/ag/10.02/status/#             # all statuses from one node
rsmp4/+/+/+/+/status/#                    # all statuses from all nodes
```

## Payload

The payload is CBOR encoded (represented here as JSON).

Every status message carries an `entries` array. A single-event message has
one entry; a batched message (when `batch_interval` is configured) has multiple.

```json
{
  "entries": [
    {
      "stream": "a73f42",
      "ts": "2026-02-24T10:00:00.000Z",
      "full": true,
      "values": {"signalgroupstatus": {"sg/1": "G", "sg/2": "r"}, "cyclecounter": 42},
      "seq": 123
    },
    {
      "stream": "a73f42",
      "ts": "2026-02-24T10:00:02.000Z",
      "values": {"signalgroupstatus": {"sg/1": "r"}, "cyclecounter": 44},
      "seq": 124
    }
  ]
}
```

| Field | Type | Description |
|---|---|---|
| `entries` | array | One or more event objects in this message |
| `ts` | ISO 8601 timestamp | The exact time the event occurred |
| `full` | boolean | `true` on full updates. Omitted on partial updates. |
| `values` | object | Status attributes |
| `stream` | string | Identifier of the original [status stream](status.md#stream-and-sequence) |
| `seq` | integer | Sequence number, incremented for each event |

### Stream and Sequence

The service MUST assign a unique non-empty `stream` string whenever it
initialises a channel counter. Sequence numbers start at 1 and increment
once per recorded entry before batching. The first entry of a new stream
MUST be full. A service that loses its counter MUST start a new stream.
Reconnecting, pausing publication and renewing a lease preserve the counter
and stream while the service retains its state.

The channel topic, stream and sequence number together identify an entry.
Replay and History MUST preserve those fields across retransmissions.
Managers MUST ignore duplicates and detect gaps only within a stream.
A new stream needs its own baseline. Buffered entries can span several
streams, so each entry carries its own identifier.

Channels without a `batch_interval` publish one entry per message. Channels
with a `batch_interval` accumulate events and flush them together, reducing
network overhead on constrained links.

## Attribute Types
Each attribute in a channel has a type that controls when it triggers publication:

### Send on Change (primary)
A change to this attribute triggers an event update. The update includes the
new value of this attribute plus the current values of all Send Along
attributes.

### Send Along (secondary)
This attribute is included in every update, but a change to its value alone
does NOT trigger an event.

This distinction is important for statuses that mix primary data with metadata.
For example, signal group status (S0001) includes:

| Attribute | Type | Why |
|---|---|---|
| `signalgroupstatus` | Send on Change | Main data — triggers updates on signal transitions |
| `stage` | Send on Change | Main data — triggers updates on stage changes |
| `cyclecounter` | Send Along | Metadata — provides timing context but shouldn't trigger updates alone |
| `basecyclecounter` | Send Along | Metadata — same as cyclecounter |

Without this distinction, the cyclecounter (which changes every second or faster)
would trigger continuous updates even when no signal groups have changed. With
it, cyclecounter values are only sent when meaningful — at the exact moment a
signal transition occurs, providing precise timing tied to the actual event.

## Periodic and Event Updates

### Periodic Updates
Periodic updates contain all attributes. They are generated:
- When the channel first starts
- Periodically according to the **periodic interval**

The periodic interval can be e.g. 1 minute, 15 minutes or 1 hour.
Fixed update windows should be aligned to clock boundaries (e.g. every 15
minutes on the quarter-hour).

### Event Updates
Event updates contain only attributes that actually changed, plus all Send
Along attributes.

For example, live data about signal groups of a traffic light controller could
use a periodic update once per minute, which sends the state of all groups,
and event updates that contain just the changed groups, generated immediately
when a group changes.

Event updates are triggered according to the **event rate**:
- **on_change**: generated immediately when a Send on Change attribute changes
- **interval**: generated at fixed intervals if any changes occurred

### Min Interval (Coalescing)
The **min interval** sets the minimum time between consecutive event
publications. Changes that occur within this window are coalesced into a single
event object. This prevents flooding during rapid state changes.

For example, setting `min_interval: 100ms` for signal group status means that
if three signal groups change within 100ms, a single event is generated
containing all three changes. For repeated changes to the same value, the
service sends the latest value and timestamps the entry at the last change.
Use batching when every transition must be preserved.

## Retention Rules

The service MUST set `full` to `true` on full entries and MUST omit it on
partial entries. A manager MUST treat an absent `full` as `false`. This rule
also applies to [Replay](replay.md) and [History](history.md).

A full entry replaces the state of the channel and MUST cover every
configured attribute and component. A partial entry updates only the
supplied attributes and component IDs. Omitted values remain unchanged.
The SXL defines which attributes are maps keyed by component ID.

The service SHOULD retain periodic snapshots. It MUST NOT retain a message
unless the last entry is full. A manager receiving a retained batch can use
its last entry directly as a baseline. MQTT's retain flag alone cannot
identify a full entry.

A retained snapshot describes the state at `ts`. A later partial update
leaves that snapshot unchanged. A new manager MUST treat it as last known
state until it has applied all intervening updates or received a fresh full
entry. If a sequence gap occurs, the manager MUST recover the missing entries
using [Fetch](fetch.md) or wait for the next full entry before treating the
state as current. A manager MUST NOT apply a partial update without a baseline.

## QoS

Each channel specifies an MQTT QoS level:

| QoS | Use case |
|---|---|
| 0 (at most once) | High-frequency data where occasional loss is acceptable (e.g. live signal groups) |
| 1 (at least once) | Data where loss is costly (e.g. aggregated traffic counts, alarms) |

## Aggregation
Each attribute can be aggregated over the channel periodic interval window:

- **sum**: total count over the window (e.g. vehicle count)
- **average**: mean over the window (e.g. speed)
- **median**: median over the window
- **max**: maximum over the window
- **min**: minimum over the window
- **count**: number of events in the window
- **std**: standard deviation over the window

Aggregated attributes are named with a suffix indicating the function, e.g. `vehicles.sum`, `speed.avg`, `speed.max`.

A channel may include multiple aggregated attributes over the same window.

Aggregated messages are published with MQTT `retain = true`. New consumers will receive the last published window immediately, and wait for the next window boundary for fresh data.

The timestamp of an aggregate is the exclusive end of its window.
Aggregation windows MUST be aligned to UTC clock boundaries (e.g. every 15 minutes on the quarter-hour). A node MUST NOT start publishing an aggregation channel mid-window — it MUST wait until the next window boundary.

## Default State
A channel configured as off by default MUST be started via a [Throttle](throttle.md)
message before it publishes data. A channel configured as on by default starts
publishing at startup, subject to the aggregation window rule above.

High-frequency channels (e.g. live signal groups) should typically default to
off. Low-frequency channels (e.g. current plan, control mode) typically default
to on, but this is not required — a status may have all its channels default to
off if the data should only flow on demand.
