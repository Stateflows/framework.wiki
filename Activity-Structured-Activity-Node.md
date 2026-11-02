# Structured Activity Node

A Structured Activity Node contains a nested Activity graph. It groups steps behind one node in the containing Activity and gives the nested graph its own Initial node and typed input/output pins. This is the UML structured activity node pattern; it does not create a separately addressed Activity behavior instance.

```mermaid
flowchart LR
    outer(Parent Activity)
    outer --> input["Input boundary"]
    subgraph nested["Structured Activity"]
        input --> normalize(Normalize)
        normalize --> output["Output boundary"]
    end
    output --> next(Parent continuation)
```

Mermaid approximation: this diagram shows the model's routing, not a complete UML Activity notation. Rounded boxes represent actions; edge labels identify token types or guards. Input/Output boxes name Stateflows boundary APIs, not UML final nodes or a claim that UML uses these box labels. Mermaid does not model pins, activity parameters, or expansion regions natively.

## Passing data through the boundary

The parent sends tokens to the structured node through its incoming object flow. Inside the node, `AddInputPin<TToken>` declares supported input types and routes each type to nested nodes. To return a value, connect a nested producer to `OutputPin<TToken>`, declare `AddOutputPin<TToken>()`, and connect the structured node's outgoing object flow to a parent node.

```csharp
.AddInitial(initial => initial.AddControlFlow("ReadAmount"))
.AddAction(
    "ReadAmount",
    async c => c.Output(125m),
    node => node.AddFlow<decimal>("Normalize"))
.AddStructuredActivity("Normalize", nested => nested
    .AddInputPin<decimal>(pin => pin.AddFlow("Round"))
    .AddAction(
        "Round",
        async c => c.Output(decimal.Round(
            c.GetTokensOfType<decimal>().Single(), 2)),
        node => node.AddFlow<decimal, OutputPin<decimal>>())
    .AddOutputPin<decimal>()
    .AddFlow<decimal>("RecordAmount"))
.AddAction("RecordAmount", async c =>
    await ledger.RecordAsync(
        c.GetTokensOfType<decimal>().Single(), c.CancellationToken))
```

The nested definition also supports actions, control nodes, event actions, and further structured nodes. Its configuration and active nodes are scoped under the containing node. A structured node can remain active across event processing; use [Behavioral Groups](https://github.com/Stateflows/framework/wiki/behavioral-groups) when referring to state-machine-embedded behaviors, which are separate behavior instances rather than nested Activity nodes.

Declare multiple input/output types with separate pins. The containing object flows
are validated against these boundary contracts, and execution collects all output
pins. `ICurrentNodeContext.InputPins` and `.OutputPins` describe this nested scope.
These APIs are available on normal, reactive, and inherited/override builders,
including iterative and parallel boundaries. Legacy `AddInput`/`AddOutput` and
`OutputNode` remain permissive but are deprecated.

See [Input Node](https://github.com/Stateflows/framework/wiki/activity-input-node), [Output Node](https://github.com/Stateflows/framework/wiki/activity-output-node), and [Parallel Activity Node](https://github.com/Stateflows/framework/wiki/activity-parallel-activity-node).
