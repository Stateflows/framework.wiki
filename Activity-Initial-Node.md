# Initial Node

An Initial Node identifies an Activity's entry point. It has no incoming flow and emits control along its outgoing flows when the Activity execution is initialized. UML notation is a small filled circle.

## Definition

```csharp
.AddInitial(initial => initial
    .AddControlFlow("LoadOrder"))
.AddAction(
    "LoadOrder",
    async c => c.Output(await orders.LoadAsync(
        orderId, c.CancellationToken)),
    node => node.AddFlow<Order>("CheckInventory"))
.AddAction("CheckInventory", async c =>
    await inventory.CheckAsync(
        c.GetTokensOfType<Order>().Single(), c.CancellationToken))
```

Stateflows permits one Initial Node per Activity scope; repeated `AddInitial` calls in that scope are rejected. Give that node multiple outgoing control flows when initialization should enable several paths. A nested structured Activity has its own scope and may declare its own Initial Node.

An [Input Node](https://github.com/Stateflows/framework/wiki/activity-input-node) instead routes incoming application tokens. A path driven solely by input tokens can start from Input without Initial; use initial control when work must begin during initialization independently of supplied tokens. See [Final Node](https://github.com/Stateflows/framework/wiki/activity-final-node) and [Activities](https://github.com/Stateflows/framework/wiki/activities).
