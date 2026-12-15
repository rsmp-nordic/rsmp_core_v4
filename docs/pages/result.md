---
title: Result
parent: Messages
nav_order: 3
permalink: /messages/result/
---

# Command Result

The node handling a [command](command.md) publishes the result to the MQTT
Response Topic supplied by the requesting node. The first four levels identify
the requesting node. The SXL and code match the command.

```
<country>/<organization>/<system>/<node>/result/<sxl>/<code>

dk/kk/ag/central/result/tlc/plan.set  # signal plan change
dk/kk/ag/10.02/result/sensor/reset    # detector reset requested by the TLC
```
