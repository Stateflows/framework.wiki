# Output Node

An output pin declares one type of object token leaving an Activity scope. It forwards matching tokens from a nested graph to the structured node's outgoing object flows in the parent graph; at the root, outputs are exposed through token responses, watches, and queries. An output pin is not an activity-final node and does not terminate execution. UML models data crossing such boundaries using pins or activity parameter nodes, depending on the modeled boundary.

```mermaid
flowchart LR
    subgraph nested["Structured Activity"]
        calculate(Calculate total) -->|decimal| output["Output boundary"]
    end
    output -->|decimal| parent(Record total)
```

Mermaid approximation: this diagram shows the model's routing, not a complete UML Activity notation. Rounded boxes represent actions; edge labels identify token types or guards. Input/Output boxes name Stateflows boundary APIs, not UML final nodes or a claim that UML uses these box labels. Mermaid does not model pins, activity parameters, or expansion regions natively.

## Definition

Connect the inner producer to `OutputPin<TToken>`, declare `AddOutputPin<TToken>()` in the nested definition, then connect the containing structured node to a parent consumer:

```csharp
.AddInitial(initial => initial.AddControlFlow("CalculateTotal"))
.AddStructuredActivity("CalculateTotal", nested => nested
    .AddInitial(initial => initial.AddControlFlow("Calculate"))
    .AddAction(
        "Calculate",
        async c => c.Output(125m),
        node => node.AddFlow<decimal, OutputPin<decimal>>())
    .AddOutputPin<decimal>()
    .AddFlow<decimal>("Record"))
.AddAction("Record", async c =>
    await ledger.RecordAsync(
        c.GetTokensOfType<decimal>().Single(), c.CancellationToken))
```

Declare a separate output pin for each supported output type. All output pins are collected, including results from iterative and parallel partitions. Exported boundary tokens are drained from the node buffer, so later inputs do not publish them again. A declared typed pin may remain unconnected, but a connected flow must have a destination type assignable to the pin; transformations are validated using their result type. A typed-only structured scope's outgoing flows must also match its declared output pins.

Output pins are boundary connectors, not general-purpose nodes needed for flows within one Activity level. They preserve transactional/streamed provenance and work with checkpoint recovery. They do not introduce a new completion or durability guarantee. See [Input Node](https://github.com/Stateflows/framework/wiki/activity-input-node), [Structured Activity Node](https://github.com/Stateflows/framework/wiki/activity-structured-activity-node), and [Data Flow](https://github.com/Stateflows/framework/wiki/activity-data-flow).

## Metadata and migration

Root output tokens are published as `TokensOutput<TToken>` notifications through the runtime-aware publisher: transactional outputs follow publication commit, while streamed outputs publish without waiting for a transaction. The Minimal APIs extension maps each root output pin to `GET /stateflows/activities/{name}/{instance}/output/{tokenType}`. It waits for the next notification by default, or watches over SSE with `stream=true`; it does not query stored output. See [Activity input and output HTTP endpoints](https://github.com/Stateflows/framework/wiki/extension-minimal-apis#activity-input-and-output-pins).

Observers can inspect `ICurrentNodeContext.OutputPins` for a containing scope. The collection uses `IPinContext` with the declared `TokenType`, name, parent, and connected flows; it does not include deprecated untyped boundaries. Registration visitors receive `OutputPinAddedAsync<TToken>`. Existing node lifecycle callbacks continue to observe pin execution.

`AddOutput()` and `OutputNode` are obsolete. Replace them with `AddOutputPin<TToken>()` and `OutputPin<TToken>` for every exported type. Legacy boundaries remain permissive. When typed output pins exist, a legacy `OutputNode` flow target keeps an untyped compatibility boundary and **does not require a matching typed output pin**. Such a scope is not typed-only at its output boundary; migrate all legacy targets to enable its full supported-type checks.
