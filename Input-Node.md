# Overview

The Input Node represents a way of passing [Tokens](https://github.com/Stateflows/framework/wiki/tokens) that are an input of [Activity](https://github.com/Stateflows/framework/wiki/Activities) or [Structured Activity Node](https://github.com/Stateflows/framework/wiki/structured-activity-node) to other nodes. It is a special type of [Node](https://github.com/Stateflows/framework/wiki/Nodes) that has no incoming [Flows](https://github.com/Stateflows/framework/wiki/Flows) and is automatically activated when the Activity/Structured Activity Node executes.

An Initial Node consists of:

* **Name**, uniquely identifying the Initial Node within the Activity,
* **Outgoing [Control Flows](https://github.com/Stateflows/framework/wiki/control-flow)**, passing [Control Token](https://github.com/Stateflows/framework/wiki/control-token) to the next Nodes.

# Definition

In UML, an Initial Node is represented as a filled circle:
```mermaid
flowchart

initial@{ shape: circle, label: " " }
initial --> action1
action1(SomeAction)
initial --> action2
action2(AnotherAction)
```

Equivalent Stateflows notation of an Initial Node:
## Lambda style
```csharp
    /* fragment of Activity definition */
    .AddInitial(b => b
        .AddControlFlow("SomeAction")
        .AddControlFlow("AnotherAction")
    )
    .AddAction("SomeAction",
        async c => {
            /* logic for the action */
        }
    )
    .AddAction("AnotherAction",
        async c => {
            /* logic for the action */
        }
    )
```

## Typed style
```csharp
    public class SomeAction : IActionNode
    {
        public async Task ExecuteAsync()
        {
            /* logic for the action */
        }
    }

    public class AnotherAction : IActionNode
    {
        public async Task ExecuteAsync()
        {
            /* logic for the action */
        }
    }

    /* fragment of Activity definition */
    .AddInitial(b => b
        .AddControlFlow<SomeAction>()
        .AddControlFlow<AnotherAction>()
    )
    .AddAction<SomeAction>()
    .AddAction<AnotherAction>()
```

> Using _lambda style_ and _typed style_ doesn't change anything for Initial Node - it is not referenced by name nor type, simple `AddInitial()` call declares it.

# Usage

The Initial Node is the entry point of an [Activity](https://github.com/Stateflows/framework/wiki/Activities) and [Structured Activity Nodes](https://github.com/Stateflows/framework/wiki/structured-activity-node) and is executed when Activity / Structured Activity Node is initialized. It is not mandatory though: Activity can define no logic on initialization, but react to incoming [Tokens](https://github.com/Stateflows/framework/wiki/tokens) using [Input Node](https://github.com/Stateflows/framework/wiki/input-node) or to incoming [Events](https://github.com/Stateflows/framework/wiki/events) using [Accept Event Action Nodes](https://github.com/Stateflows/framework/wiki/accept-event-action-node).