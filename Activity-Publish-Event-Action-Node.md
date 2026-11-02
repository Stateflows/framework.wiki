# Publish Event Action Node

A Publish Event Action Node generates a typed notification and publishes it from the current behavior. It is useful when other behaviors or subscribers should observe an event without choosing a single target behavior. In a UML Activity it is an action that sends a signal.

## Definition

Use the generic event overload to construct the notification; its outgoing control flow continues after publication:

```csharp
public sealed record OrderDispatched(string OrderId);
```

The following fragment belongs inside the relevant method or builder callback:

```csharp
.AddPublishEventAction<OrderDispatched>(
    "PublishDispatch",
    async c => new OrderDispatched(
        c.GetTokensOfType<string>().Single()),
    node => node.AddControlFlow("Continue"))
.AddAction("Continue", async c =>
    await audit.RecordAsync("dispatch-published", c.CancellationToken))
```

The publish action does not select a `BehaviorId` or return an application token to the local graph. Use [Send Event Action Node](https://github.com/Stateflows/framework/wiki/activity-send-event-action-node) for a directed send to one behavior, or [Accept Event Action Node](https://github.com/Stateflows/framework/wiki/activity-accept-event-action-node) to handle an incoming event.

## Streaming publication ownership

During [Activity streaming](https://github.com/Stateflows/framework/wiki/activity-streaming#shared-values-and-publication-boundaries), streamed and mixed firings publish immediately without an explicit `ImmediatePublish` header. Observers can receive their notifications before the network's corresponding values and marking are checkpointed. Those publications cannot be retracted if the invocation or a later checkpoint fails.

Pure transactional firings normally buffer publications until their regular call commits and discard them if it fails; an explicit immediate-publication policy still applies. A regular publication commit is not a checkpoint of the whole live network. These rules also apply to `context.Behavior.Publish(...)` inside ordinary action callbacks.
