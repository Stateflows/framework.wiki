# Control Flow

A control flow carries execution permission from one node to another without carrying an application token. It corresponds to the solid-line control flow in a UML Activity Diagram. Add it from the source node using `AddControlFlow(...)`.

## Defining control flows

```csharp
.AddInitial(node => node
    .AddControlFlow("ReserveInventory"))
.AddAction(
    "ReserveInventory",
    async c => await inventory.ReserveAsync(orderId, c.CancellationToken),
    node => node.AddControlFlow("PackOrder"))
.AddAction(
    "PackOrder",
    async c => await shipping.PackAsync(orderId, c.CancellationToken),
    node => node.AddControlFlow<FinalNode>())
.AddFinal()
```

`AddControlFlow<TTargetNode>()` uses the target node type's Stateflows name; the string overload is useful for lambda-defined nodes. Control-flow guards can restrict traversal. Control flows are also used by Initial, Final, Decision, Fork, Join, and Merge nodes; they do not make values available through `GetTokensOfType<T>()`.

Use [Data Flow](https://github.com/Stateflows/framework/wiki/activity-data-flow) for values and [Flows](https://github.com/Stateflows/framework/wiki/activity-flows) for guards and transformations shared by flow kinds.
