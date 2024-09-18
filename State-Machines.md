# Overview

State Machine is a [Behavior](https://github.com/Stateflows/framework/wiki/behaviors) type that is build on a concept of [UML State Machine](https://www.uml-diagrams.org/state-machine-diagrams.html).

State Machine consists of:

1. Unique name that identifies State Machine Class,
2. Set of [States](https://github.com/Stateflows/framework/wiki/states) that are representing **stable configurations** of State Machine (current state),
3. Set of [Transitions](https://github.com/Stateflows/framework/wiki/transitions) that are connecting States and representing the way to **change** current state of State Machine.

States can be nested via [Composite States](https://github.com/Stateflows/framework/wiki/composite-state), creating tree-like structure. Current state of State Machine is represented by **stack** of States that are currently active.

# Definition
Let's consider simple example of State Machine that represents generic business object called 'Document'. It has:
* two states, 'New' and 'Confirmed',
* one transition that changes state from 'New' to 'Confirmed', triggered by event 'Confirm'.

This is how it looks in UML:
```mermaid
stateDiagram-v2
direction LR
[*] --> New
New --> Confirmed : Confirm
```
Equivalent Stateflows notation of State Machine can be done directly in `Program.cs` file:

```csharp
using Stateflows;
using Stateflows.StateMachines;

var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddStateflows(b => b
        .AddStateMachine("Document", b => b
            .AddInitialState("New", b => b
                .AddTransition<Confirm>("Confirmed")
            )
            .AddState("Confirmed")
        )
    );
```
Yet, it is recommended to define State Machines as separate classes:

```csharp
using Stateflows.StateMachines;

namespace Example
{
    public class Document : IStateMachine
    {
        public void Build(IStateMachineBuilder builder) => builder
            .AddInitialState("New", b => b
                .AddTransition<Confirm>("Confirmed")
            )
            .AddState("Confirmed");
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

## Notation structure
Stateflows heavily uses so-called _lambda builder pattern_ to model nested structures. General idea is to have a lambda with fluent interface builder per nesting level.
```csharp
    // not actual method names ;-)
    .AddContainer(b => b // 'b' stands for 'builder'
        .AddItem(b => b // next level of structure - next lambda builder
            .AddSubitem()
        )
        .AddItem() // lambda builders are often optional in Stateflows
    )
```
Such approach is used to define Transitions within States, States within Composite States etc.

# Interacting with State Machines

State Machine Instance can be interacted with by sending [Events](https://github.com/Stateflows/framework/wiki/events) to it. In order to do that, instance handle must be located using [`IStateMachineLocator`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows.Common/StateMachines/Interfaces/IStateMachineLocator.cs):

```csharp
using Stateflows;
using Stateflows.StateMachines;

namespace Example
{
    public class DocumentService(IStateMachineLocator locator) // IStateMachineLocator is available via Dependency Injection
    {
        public Task ConfirmAsync(int documentId)
        {
            if (locator.TryLocateStateMachine(new StateMachineId("Document", documentId.ToString()), out var document))
            {
                await document.SendAsync(new Confirm());
            }
        }
    }
}
```