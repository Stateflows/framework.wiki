# Overview

Data Store Node represents a storage mechanism in an [Activity](https://github.com/Stateflows/framework/wiki/Activities). Every [Token](https://github.com/Stateflows/framework/wiki/tokens) that has passed to it is stored and always passed on to output [Flows](https://github.com/Stateflows/framework/wiki/flows) - as a result those Flows are considered _always activated_.

A Data Store Node consists of:

* **Name**, uniquely identifying the Data Store Node within the Activity,
* **Incoming [Flows](https://github.com/Stateflows/framework/wiki/flows)**, passing input [Tokens](https://github.com/Stateflows/framework/wiki/tokens) into the node,
* **Outgoing [Flows](https://github.com/Stateflows/framework/wiki/flows)**, passing output Tokens outside the node.

# Definition

In UML, a Data Store Node is represented as a rectangle:
```mermaid
flowchart

initial@{ shape: circle, label: " " }
initial --> producer
producer(DataProducer)
producer -->|Data| store
store[DataStore]
store -->|Data| processor
processor(DataProcessor)
time@{ shape: hourglass, label: "Every hour" }
time --> processor
```

Equivalent Stateflows notation of a Data Store Node:
## Lambda style
```csharp
    /* fragment of Activity definition */
    .AddInitial(b => b
        .AddControlFlow("DataProducer")
    )
    .AddAction("DataProducer",
        async c => {
            /* logic that produces data */
        },
        b => b.AddFlow<Data>(DataStoreNode.Name)
    )
    .AddDataStore(b => b
        .AddFlow<Data>("DataProcessor")
    )
    .AddAction("DataProcessor",
        async c =>
        {
            /* processing logic */
        }
    )
    .AddTimeEventAction<EveryHour>(b => b
        .AddControlFlow("DataProcessor")
    )
```

> Using _lambda style_ means that the Data Store Node is defined by its name and logic, with flows specified using a fluent builder.

## Typed style
```csharp
    public class StoreData : IDataStoreNode
    {
        public async Task ExecuteAsync()
        {
            /* logic to store data */
        }
    }

    public class NextNode : IActionNode
    {
        public async Task ExecuteAsync()
        {
            /* subsequent logic */
        }
    }

    /* fragment of Activity definition */
    .AddDataStore<StoreData>(b => b
        .AddFlow<Data, NextNode>()
    )
    .AddAction<NextNode>()
```

> Using _typed style_ means that the Data Store Node is represented by a class implementing the [`IDataStoreNode`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/Activities/Interfaces/Model/IDataStoreNode.cs) interface.
