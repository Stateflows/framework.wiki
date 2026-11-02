# Activity Nodes

Nodes are the vertices of a UML Activity graph. A node performs work, routes tokens, accepts an event, or defines an execution boundary. Flows connect the nodes and determine when and with what data a target can execute.

## Node definition styles

Lambda-defined nodes use a string name and callbacks:

```csharp
.AddAction(
    "Produce",
    async c => c.Output(42),
    node => node.AddFlow<int>("Handle"))
.AddAction("Handle", async c =>
{
    var value = c.GetTokensOfType<int>().Single();
    await processor.HandleAsync(value, c.CancellationToken);
})
```

Action nodes can also be defined as classes implementing `IActionNode`. Such actions can receive services and declared input/output token interfaces through constructor injection; see [Action Node](https://github.com/Stateflows/framework/wiki/activity-action-node). Built-in UML node types such as `FinalNode` and `DecisionNode<TToken>` can be referenced with typed builder overloads instead of string names.

## Node roles

| Role | Nodes |
|---|---|
| Entry, exit, and boundary | [Initial](https://github.com/Stateflows/framework/wiki/activity-initial-node), [Final](https://github.com/Stateflows/framework/wiki/activity-final-node), [Input](https://github.com/Stateflows/framework/wiki/activity-input-node), [Output](https://github.com/Stateflows/framework/wiki/activity-output-node) |
| Executable work and event acceptance | [Action](https://github.com/Stateflows/framework/wiki/activity-action-node), [Accept Event](https://github.com/Stateflows/framework/wiki/activity-accept-event-action-node), [Send Event](https://github.com/Stateflows/framework/wiki/activity-send-event-action-node), [Publish Event](https://github.com/Stateflows/framework/wiki/activity-publish-event-action-node), [Time Event](https://github.com/Stateflows/framework/wiki/activity-time-event-action-node) |
| Routing and synchronization | [Decision](https://github.com/Stateflows/framework/wiki/activity-decision-node), [Merge](https://github.com/Stateflows/framework/wiki/activity-merge-node), [Fork](https://github.com/Stateflows/framework/wiki/activity-fork-node), [Join](https://github.com/Stateflows/framework/wiki/activity-join-node) |
| Data retention and nested execution | [Data Store](https://github.com/Stateflows/framework/wiki/activity-data-store-node), [Structured](https://github.com/Stateflows/framework/wiki/activity-structured-activity-node), [Iterative](https://github.com/Stateflows/framework/wiki/activity-iterative-activity-node), [Parallel](https://github.com/Stateflows/framework/wiki/activity-parallel-activity-node) Activity Nodes |

Nodes are uniquely identified within their containing Activity scope. Nested nodes belong to their structured Activity, not to the containing graph's top-level namespace. Node defaults and how they affect activation and token reuse are described in [Implicit Fork and Join](https://github.com/Stateflows/framework/wiki/activity-implicit-fork-and-join).

Typed boundaries use `AddInputPin<TToken>` and `AddOutputPin<TToken>`. Each declared
type is a distinct boundary node, represented by `NodeType.Input` or `NodeType.Output`.
Their `IPinContext` metadata exposes `TokenType`, name, parent, and connected flows.
Containing node contexts expose scoped `InputPins` and `OutputPins` collections.
`OutputPin<TToken>` is the preferred typed flow target. Legacy untyped boundary
builders and `OutputNode` are deprecated; see the Input and Output pages for migration.

Executable nodes and structured Activity nodes can also register exception handlers. See [Activity Exception Handling](https://github.com/Stateflows/framework/wiki/activity-exception-handling) for exception routing, matching, and examples.
