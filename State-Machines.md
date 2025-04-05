# Overview

State Machine is a [Behavior](https://github.com/Stateflows/framework/wiki/behaviors) type that is build on a concept of [UML State Machine](https://www.uml-diagrams.org/state-machine-diagrams.html).

State Machine consists of:

1. Unique name that identifies State Machine Class,
2. Set of [States](https://github.com/Stateflows/framework/wiki/states) that are representing **stable configurations** of State Machine (current state),
3. Set of [Transitions](https://github.com/Stateflows/framework/wiki/transitions) that are connecting States and representing the way to **change** current state of State Machine.

## Features

Stateflows State Machine engine supports following features:

### States and Transitions

[States](https://github.com/Stateflows/framework/wiki/states) are representing stable configurations of State Machine instance. [Transitions](https://github.com/Stateflows/framework/wiki/transitions) that are connecting States are representing rules that must be followed to change active State: Trigger describing an Event that causes the change, Guard that checks if change can happen and Effect that causes side effect of change.

### Internal Transitions

[States](https://github.com/Stateflows/framework/wiki/state) can define [Internal Transitions](https://github.com/Stateflows/framework/wiki/internal-transition) that can react to incoming Event without changing current States configuration.

### Default Transitions

[States](https://github.com/Stateflows/framework/wiki/states) can define [Default Transitions](https://github.com/Stateflows/framework/wiki/default-transition) which are automaticaly triggered whenever they are available in current States configuration.

### Else Transitions

All kinds of [Transitions](https://github.com/Stateflows/framework/wiki/transitions) are supporting [else Transitions](https://github.com/Stateflows/framework/wiki/transitions#else-transitions) to enable developers to model if-else or switch-else scenarios of States flow.

### Choice and Junction

States flow can also be controlled by using Choice and Junction pseudostates.

### Hierarchy

States can be nested via [Composite States](https://github.com/Stateflows/framework/wiki/composite-state) and [Orthogonal States](https://github.com/Stateflows/framework/wiki/orthogonal-state), creating tree-like structure. Current state of State Machine is represented by **tree** of States that are currently active.

### Orthogonality

[Orthogonal States](https://github.com/Stateflows/framework/wiki/orthogonal-state) have multiple [Regions](https://github.com/Stateflows/framework/wiki/regions) that contain [States](https://github.com/Stateflows/framework/wiki/states). States from different Regions can be active at the same time, enabling developers to model independent scenarios within one model - just like CapsLock and NumLock can have independent state in one keyboard.

### Fork and Join

[States](https://github.com/Stateflows/framework/wiki/states) that are orthognal to each other can be entered simultanously using Fork and exited simultanously using Join pseudostates.

### Multi-level Transitions

[Transitions](https://github.com/Stateflows/framework/wiki/transitions) can connect any two [States](https://github.com/Stateflows/framework/wiki/states), regardless of their nesting scope and relation (except for States located in orthogonal [Regions](https://github.com/Stateflows/framework/wiki/regions)).

### Scheduling

[Transitions](https://github.com/Stateflows/framework/wiki/transitions) can be triggered by Time Events, which are automaticaly dispatched by Stateflows.

### Event deferral

Any [State](https://github.com/Stateflows/framework/wiki/states) can declare to defer an Event of specific type; if such Event will be sent to State Machine instance when given State is active, Event will be stored for future use - and dispatched immediatelly when it will no longer be deferred by any active State.

### Exceptions handling

Any Exception thrown by State Machine code is sent to it as an Event and can trigger any [Transition](https://github.com/Stateflows/framework/wiki/transitions).

### Behavior embedding

State Machine can embed other Behaviors in its structure, delegating long-running tasks to Actions and Acitivities to be executed outside State Machine instance.

### Observability

Developer can register a class that implements [`IStateMachineObserver`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/IStateMachineObserver.cs) or [`IStateMachineInterceptor`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/IStateMachineInterceptor.cs) interface in order to observe the internal flow of State Machine as well as to influence it.

### Versioning

State Machine definition can be versioned, adding new version does not influence instances which are already running.

### Redefinition

State Machine definition can be reused and extended by other State Machine.

# Definition
Let's consider simple example of State Machine that represents generic business object called 'Document'. It has:
* two states, 'New' and 'Confirmed',
* one transition that changes state from 'New' to 'Confirmed', triggered by event 'Confirm'.

This is how it looks in UML:
```mermaid
stateDiagram-v2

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
Above example State Machine directly in `Program.cs` file - it is the simplest way to define it. Yet, for most scenarions it is recommended to define State Machines as separate classes:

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

State Machine Behavior can be interacted with by sending [Events](https://github.com/Stateflows/framework/wiki/events) to it. In order to do that, Behavior handle must be located using [`IStateMachineLocator`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows.Common/StateMachines/Interfaces/IStateMachineLocator.cs):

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