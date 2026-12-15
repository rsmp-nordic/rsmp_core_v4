---
title: Versioning
nav_order: 7
permalink: /versioning/
---

# Versioning

## RSMP Core

All RSMP 4 releases use `rsmp4` as the first [MQTT topic level](mqtt.md#topic-paths).
The prefix stays the same across minor and patch releases. It is independent
of the node ID, the SXL version and the MQTT version.

A broker can carry traffic for multiple protocols or major versions.
An RSMP 4 subscriber can select all RSMP 4 traffic with one filter.

```
rsmp4/#  # all RSMP 4 topics on the broker
```

## MQTT
Each node must use an MQTT version supported by the broker.
