---
title: Presence
parent: Messages
nav_order: 0
permalink: /messages/presence/
---

# Presence

A node publishes its availability under `rsmp4/` followed by its four-level
node ID and the message type `presence`.

```
rsmp4/<country>/<organization>/<system>/<node>/presence
```

## Connect

After connecting, the node publishes its online state.

```mermaid
graph TD
    A[Node 10.02] -->|rsmp4/dk/kk/ag/10.02/presence: online| Broker
    Broker -->|rsmp4/dk/kk/ag/10.02/presence: online| B[Subscribing node]
```

## Disconnect

Before a graceful disconnect, the node can publish its shutdown state.

```mermaid
graph TD
    A[Node 10.02] -->|rsmp4/dk/kk/ag/10.02/presence: shutdown| Broker
    Broker -->|rsmp4/dk/kk/ag/10.02/presence: shutdown| B[Subscribing node]
```

When connecting, the node sets a [Last Will](https://www.hivemq.com/blog/mqtt-essentials-part-9-last-will-and-testament/)
on the same presence topic. The broker publishes it if the node disconnects
unexpectedly.

```mermaid
graph TD
    Broker -->|rsmp4/dk/kk/ag/10.02/presence: offline| B[Subscribing node]
```

## Retained messages

Presence messages SHOULD be retained so that a new subscriber immediately
receives the last known state of each matching node.

```
rsmp4/dk/kk/ag/10.02/presence  # one node
rsmp4/dk/kk/ag/+/presence      # all nodes in the system
rsmp4/+/+/+/+/presence         # all nodes
```
