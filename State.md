# Overview

State (sometimes referred to as Simple State) represents stable configuration of [State Machine](https://github.com/Stateflows/framework/wiki/state-machines).

Simple State consist of:

* **Name**, uniquely identifying State within State Machine,
* **Parent State**, if State is a substate of [Composite State](https://github.com/Stateflows/framework/wiki/composite-state) or [Orthogonal State](https://github.com/Stateflows/framework/wiki/orthogonal-state),
* **OnEntry**, logic that is executed when State is entered,
* **OnExit**, logic that is executed when State is exited,
* Set of **outgoing [Transitions](https://github.com/Stateflows/framework/wiki/transitions)**.


# Definition


In UML, Simple State is represented by rounded rectangle:
```mermaid
stateDiagram-v2
SimpleState --> AnotherState
```

If there is any logic within State, it is described textually below State name:
```mermaid
stateDiagram-v2
SimpleState<br/>/onEntry<br/>/onExit --> AnotherState
```

Equivalent Stateflows notation of States:
## Lambda style
```csharp
    /* fragment of State Machine definition */
    .AddState("SimpleState", b => b
        .AddOnEntry(async c => /* logic here */)
        .AddOnExit(async c => /* logic here */)
        .AddDefaultTransition("AnotherState")
    )
    .AddState("AnotherState")
```

> Using _lambda style_ here means that State is referred to by string name and each bit of State logic is implemented as lambda function passed as parameters to `AddOn*` methods in State definition.

## Typed style
```csharp
    public class SimpleState : IStateEntry, IStateExit
    {
        public async Task OnEntryAsync()
        {
            /* logic here */
        }

        public async Task OnExitAsync()
        {
            /* logic here */
        }
    }

    public class AnotherState : IState
    { }

    /* fragment of State Machine definition */
    .AddState<SimpleState>(b => b
        .AddDefaultTransition<AnotherState>()
    )
    .AddState<AnotherState>()
```
> Using _typed style_ here means that State is a class that is referenced in typed overloads of `Add*` methods in State Machine definition.

Class can be used as State if it implements at least one interface from `IState*` family:
- [`IState`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/IState.cs#L10) - simply represents State,
- [`IStateEntry`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/IState.cs#L13) - represents State with OnEntry logic implemented as `OnEntryAsync()` method,
- [`IStateExit`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/IState.cs#L18) - represents State with OnExit logic implemented as `OnExitAsync()` method,
- [`IStateDefinition`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/IState.cs#L23) - represents State with additional `Build()` method that allows to extend its definition, for example to define Transitions within State class.

State logic may also be split into several classes like in the example:

```csharp
    public class SimpleState : IState
    { }

    public class SimpleEntry : IStateEntry
    {
        public async Task OnEntryAsync()
        {
            /* logic here */
        }
    }

    public class SimpleExit : IStateExit
    {
        public async Task OnExitAsync()
        {
            /* logic here */
        }
    }

    public class AnotherState : IState
    { }

    /* fragment of State Machine definition */
    .AddState<SimpleState>(b => b
        .AddOnEntry<SimpleEntry>()
        .AddOnExit<SimpleExit>()

        .AddDefaultTransition<AnotherState>()
    )
    .AddState<AnotherState>()
```
This technique enables reusing of State's logic, but there is an important concern of [State identity](https://github.com/Stateflows/framework/wiki/state-identity) to be considered.