# Fork

Fork is a type of [Pseudostate](https://github.com/Stateflows/framework/wiki/state-machine-pseudostates) used in [State Machines](https://github.com/Stateflows/framework/wiki/state-machines) to model concurrent transitions. It allows the State Machine to split its flow into multiple parallel paths, each leading to a different target state.

Each Transition outgoing from a Fork **must** be targeted in a [State](https://github.com/Stateflows/framework/wiki/state-machine-states) or [Pseudostate](https://github.com/Stateflows/framework/wiki/state-machine-pseudostates) defined in different orthogonal [Region](https://github.com/Stateflows/framework/wiki/state-machine-regions) of [Orthogonal State](https://github.com/Stateflows/framework/wiki/state-machine-orthogonal-state).

All [Transitions](https://github.com/Stateflows/framework/wiki/state-machine-transitions) coming out from a Fork are [Default Transitions](https://github.com/Stateflows/framework/wiki/state-machine-default-transition) - they are not explicitly triggered by an [Event](https://github.com/Stateflows/framework/wiki/events).

As Fork is a Pseudostate and not a [State](https://github.com/Stateflows/framework/wiki/state-machine-states), the State Machine cannot stop its flow on it. Therefore, no Guards are allowed in Transitions outgoing from a Fork.

## Definition

In UML, a Fork pseudostate is represented by a horizontal or vertical bar with multiple outgoing transitions:

```mermaid
stateDiagram-v2
state Fork <<fork>>
[*] --> InitialState
InitialState --> Fork : TriggerEvent
state ParallelStates {
    State1
    --
    State2
    --
    State3
}
Fork --> State1
Fork --> State2
Fork --> State3
```

Equivalent Stateflows notation of a Fork pseudostate:

### Lambda style

Definition fragment (inside the builder callback):

```csharp
    /* fragment of State Machine definition */
    .AddInitialState("InitialState", b => b
        .AddTransition<TriggerEvent>("Fork")
    )
    .AddFork("Fork", b => b
        .AddTransition("State1")
        .AddTransition("State2")
        .AddTransition("State3")
    )
    .AddOrthogonalState("ParallelStates", parallel => parallel
        .AddRegion(region => region.AddInitialState("State1"))
        .AddRegion(region => region.AddInitialState("State2"))
        .AddRegion(region => region.AddInitialState("State3")))
```

If there is just one Fork in the State Machine, a shortened notation with the default name can be used:

### Unnamed pseudostate shorthand

Definition fragment (inside the builder callback):

```csharp
    /* fragment of State Machine definition */
    .AddInitialState("InitialState", b => b
        .AddTransition<TriggerEvent>(Fork.Name)
    )
    .AddFork(b => b // no name provided here, default name is used
        .AddTransition("State1")
        .AddTransition("State2")
        .AddTransition("State3")
    )
    .AddOrthogonalState("ParallelStates", parallel => parallel
        .AddRegion(region => region.AddInitialState("State1"))
        .AddRegion(region => region.AddInitialState("State2"))
        .AddRegion(region => region.AddInitialState("State3")))
```

> Using _lambda style_ means that the Fork pseudostate and its Transitions are defined using string names.

### Typed style

Definition fragment (inside the builder callback):

```csharp
    /* fragment of State Machine definition */
    .AddInitialState<InitialState>(b => b
        .AddTransition<TriggerEvent, Fork>()
    )
    .AddFork(b => b
        .AddTransition<State1>()
        .AddTransition<State2>()
        .AddTransition<State3>()
    )
    .AddOrthogonalState("ParallelStates", parallel => parallel
        .AddRegion(region => region.AddInitialState<State1>())
        .AddRegion(region => region.AddInitialState<State2>())
        .AddRegion(region => region.AddInitialState<State3>()))
```

> Using _typed style_ here means that the Fork pseudostate is represented by a class, in the example predefined [`Fork`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Classes/Model/Fork.cs) class is used.

[`Fork`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Classes/Model/Fork.cs) class can be used as a target for typed style Transitions if the State Machine contains _just one_ Fork. If there are more Forks, there is an important concern of [State identity](https://github.com/Stateflows/framework/wiki/state-machine-state-identity) to be considered.
