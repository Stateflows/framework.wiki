# Overview

Join is a type of [Pseudostate](https://github.com/Stateflows/framework/wiki/pseudostates) used in [State Machines](https://github.com/Stateflows/framework/wiki/state-machines) to model the synchronization of multiple parallel transitions. It allows the State Machine to wait for all incoming transitions to complete before continuing to a single outgoing transition.

Each Transition incoming to a Join **must** originate from a [State](https://github.com/Stateflows/framework/wiki/states) or [Pseudostate](https://github.com/Stateflows/framework/wiki/pseudostates) defined in different orthogonal [Regions](https://github.com/Stateflows/framework/wiki/regions) of an [Orthogonal State](https://github.com/Stateflows/framework/wiki/orthogonal-state).

All [Transitions](https://github.com/Stateflows/framework/wiki/transitions) incoming to a Join are [Default Transitions](https://github.com/Stateflows/framework/wiki/default-transition) - they are not explicitly triggered by an [Event](https://github.com/Stateflows/framework/wiki/events). Also, no Guards are allowed in Transitions incoming to a Join.

As Join is a Pseudostate and not a [State](https://github.com/Stateflows/framework/wiki/states), the State Machine cannot stop its flow on it. Therefore, Join must have **exactly one** outgoing [Transition](https://github.com/Stateflows/framework/wiki/transitions) which must follow the same restrictions as incoming Transitions: no Trigger nor Guard is allowed there.

## Definition

In UML, a Join pseudostate is represented by a horizontal or vertical bar with multiple incoming transitions and a single outgoing transition:

```mermaid
stateDiagram-v2
state Join <<join>>
[*] --> ParallelStates
state ParallelStates {
    [*] --> State1
    --
    [*] --> State2
    --
    [*] --> State3
}
State1 --> Join
State2 --> Join
State3 --> Join
Join --> FinalState
```

Equivalent Stateflows notation of a Join pseudostate:

## Lambda style

```csharp
    /* fragment of State Machine definition */
    .AddState("State1", b => b
        .AddTransition("Join")
    )
    .AddState("State2", b => b
        .AddTransition("Join")
    )
    .AddState("State3", b => b
        .AddTransition("Join")
    )
    .AddJoin("Join", b => b
        .AddTransition("FinalState")
    )
    .AddState("FinalState")
```

If there is just one Join in the State Machine, a shortened notation with the default name can be used:

## Lambda style

```csharp
    /* fragment of State Machine definition */
    .AddState("State1", b => b
        .AddTransition(Join.Name)
    )
    .AddState("State2", b => b
        .AddTransition(Join.Name)
    )
    .AddState("State3", b => b
        .AddTransition(Join.Name)
    )
    .AddJoin(b => b // no name provided here, default name is used
        .AddTransition("FinalState")
    )
    .AddState("FinalState")
```

> Using _lambda style_ means that the Join pseudostate and its Transitions are defined using string names.

## Typed style

```csharp
    /* fragment of State Machine definition */
    .AddState<State1>(b => b
        .AddTransition<Join>()
    )
    .AddState<State2>(b => b
        .AddTransition<Join>()
    )
    .AddState<State3>(b => b
        .AddTransition<Join>()
    )
    .AddJoin(b => b
        .AddTransition<FinalState>()
    )
    .AddState<FinalState>()
```

> Using _typed style_ here means that the Join pseudostate is represented by a class, in the example predefined [`Join`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Classes/Model/Join.cs) class is used.

[`Join`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Classes/Model/Join.cs) class can be used as a target for typed style Transitions if the State Machine contains _just one_ Join. If there are more Joins, there is an important concern of [State identity](https://github.com/Stateflows/framework/wiki/state-identity) to be considered.
