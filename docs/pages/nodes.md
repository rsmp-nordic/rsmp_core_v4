---
title: Nodes
nav_order: 4
---

# Nodes

In RSMP 3, a supervisor initiates communication and a site responds.
In RSMP 4, both are **nodes**. A node can implement the **manager** end of
a [module](modules.md), the **service** end, or both.

For example, a traffic light controller (TLC) can receive a command from a
central system and send a command to a detector. The controller acts as a service
in the first exchange and as a manager in the second.

```mermaid
graph LR
    A[Central system] -->|Set signal plan| B[TLC]
    B -->|Reset detector| C[Detector]
```

A central system can also provide a service to another central system, for
example by letting it activate a traffic management scenario.

## Node ID

The first four levels of an [MQTT topic](mqtt.md#topic-paths) identify a node.
For `dk/kk/ag/10.02`, the country is `dk`, the organization is `kk`, the
system is `ag` and the local node identifier is `10.02`. Two systems can
use the same local identifier without sharing a topic.

A node uses the same ID in both roles. For a [command](command.md) or
[fetch](fetch.md), the topic starts with the ID of the node handling the
request. The MQTT Response Topic starts with the ID of the requesting node.

The TLC receives the first command and the second result under `dk/kk/ag/10.02`.

```
dk/kk/ag/10.02/command/tlc/plan.set   # central system sends a command to the TLC
dk/kk/ag/central/result/tlc/plan.set  # TLC replies to the central system

dk/kk/ag/10.03/command/sensor/reset   # TLC sends a command to the detector
dk/kk/ag/10.02/result/sensor/reset    # detector replies to the TLC
```
