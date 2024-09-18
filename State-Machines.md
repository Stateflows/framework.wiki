# Overview

State Machine is a Behavior type that is build on a concept of [UML State Machine](https://www.uml-diagrams.org/state-machine-diagrams.html).

State Machine consists of:

1. Unique name that identifies State Machine class,
2. Set of [States](https://github.com/Stateflows/framework/wiki/states) that are representing **stable configurations** of State Machine (current state),
3. Set of [Transitions](https://github.com/Stateflows/framework/wiki/transitions) that are connecting States and representing the way to **change** current state of State Machine.

States can be nested via [Composite States](https://github.com/Stateflows/framework/wiki/composite-state), creating tree-like structure. Current state of State Machine is represented by **stack** of States that are currently active.

# Definition

State Machine can be defined directly in `Program.cs` file:
##### Lambda-based notation
```csharp
using Stateflows;
using Stateflows.StateMachines;

var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddStateflows(b => b
        .AddStateMachine("document", b => b
            .AddInitialState("new", b => b
                .AddTransition<Confirm>("confirmed")
            )
            .AddState("confirmed")
        )
    );
```

Yet, it is recommended to define State Machine as separate class:
##### Type-based notation
```csharp
using Stateflows.StateMachines;

namespace Example
{
    public class Document : IStateMachine
    {
        public void Build(IStateMachineBuilder builder) => builder
            .AddInitialState("new", b => b
                .AddTransition<Confirm>("confirmed")
            )
            .AddState("confirmed");
    }
}
```

...and then register it in `Program.cs` file:

```csharp
using Stateflows;
using Example;

var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddStateflows(b => b
        .AddStateMachine<Document>()
    );
```

Type-based definition presented above requires class that implements interface [`IStateMachine`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/IStateMachine.cs).