# Final Node

A Final Node marks completion of the current Activity execution. In UML Activity notation it is the activity-final symbol: a filled circle inside an outer circle. When execution reaches it, the Activity execution is terminated; it has no outgoing flow.

## Definition

Declare one with `AddFinal()` and route a control or object flow to it:

```csharp
.AddInitial(node => node.AddControlFlow("CapturePayment"))
.AddAction(
    "CapturePayment",
    async c => await payments.CaptureAsync(paymentId, c.CancellationToken),
    node => node.AddControlFlow<FinalNode>())
.AddFinal()
```

Final Nodes are useful for ending a normal path or stopping an iterative structured Activity early. A Final Node is not interchangeable with an Output Node: the latter exports data from a nested Activity and does not itself signify completion. See [Structured Activity Node](https://github.com/Stateflows/framework/wiki/activity-structured-activity-node), [Iterative Activity Node](https://github.com/Stateflows/framework/wiki/activity-iterative-activity-node), and [Output Node](https://github.com/Stateflows/framework/wiki/activity-output-node).
