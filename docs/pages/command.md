---
title: Command
parent: Messages
nav_order: 2
permalink: /messages/command/
---

# Command

The first four levels identify the node that executes the command. The SXL
and code identify the operation.

```
<country>/<organization>/<system>/<node>/command/<sxl>/<code>

dk/kk/ag/10.02/command/tlc/plan.set  # set signal plan
dk/kk/ag/10.03/command/sensor/reset  # reset a detector
```

The payload contains the command parameters. When a command targets a specific
component, the component is included in the payload:

```json
{
  "component": "dl/radar/1",
  "values": {"action": "reset"}
}
```

When the command applies to the node as a whole, the `component` field is
omitted.

## Result

The requesting node MUST set the MQTT Response Topic to its own four-level node ID
followed by `result` and the same SXL and code as the command. The responding
node publishes the [result](result.md) to that topic.

```
dk/kk/ag/10.02/command/tlc/plan.set   # command sent to the controller
dk/kk/ag/central/result/tlc/plan.set  # response sent to the requesting node
```
