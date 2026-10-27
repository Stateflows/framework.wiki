# Final State

Final State represents stable configuration of [State Machine](https://github.com/Stateflows/framework/wiki/state-machines). There can be exactly one Final State per [Region](https://github.com/Stateflows/framework/wiki/state-machine-regions) (if Final State is a substate of [Composite State](https://github.com/Stateflows/framework/wiki/state-machine-composite-state) or [Orthogonal State](https://github.com/Stateflows/framework/wiki/state-machine-orthogonal-state)) or exactly one per State Machine (if Final State is defined on State Machine's main level).

Final State can't have any outgoing Transitions and, when reached, cannot be exited explicitly. It can be exited only implicitly when parent State is exited.

Final State can't define any OnEntry / OnExit logic.

Outcome of reaching Final State differs depending on its owner:
- [Composite States](https://github.com/Stateflows/framework/wiki/state-machine-composite-state) and [Orthogonal States](https://github.com/Stateflows/framework/wiki/state-machine-orthogonal-state) are finalized when Final States in all their [Regions](https://github.com/Stateflows/framework/wiki/state-machine-regions) are reached,
- State Machine Behavior is finalized when Final State that is a direct child of a State Machine is reached.

Final State consist of:

* **Name**, uniquely identifying Final State within State Machine,
* **Parent State**, if Final State is a substate of [Composite State](https://github.com/Stateflows/framework/wiki/state-machine-composite-state) or [Orthogonal State](https://github.com/Stateflows/framework/wiki/state-machine-orthogonal-state).

## Definition

In UML, Final State is represented by double circle:
```mermaid
stateDiagram-v2
InitialState --> [*] : Finish
```

Equivalent Stateflows notation of States:
### Lambda style
Definition fragment (inside the builder callback):

```csharp
    /* fragment of State Machine definition */
    .AddState("InitialState", b => b
        .AddTransition<Finish>("final")
    )
    .AddFinalState("final")
```

If there is just one Final State in State Machine, shortened notation with default name can be used:
### Unnamed final-state shorthand
Definition fragment (inside the builder callback):

```csharp
    /* fragment of State Machine definition */
    .AddState("InitialState", b => b
        .AddTransition<Finish>(FinalState.Name)
    )
    .AddFinalState() // no name provided here, default name used
```

> Using _lambda style_ here means that Final State is referred to by string name.

### Typed style
```csharp
    public class InitialState : IState
    { }

```

Definition fragment (inside the builder callback):

```csharp
    /* fragment of State Machine definition */
    .AddState<InitialState>(b => b
        .AddTransition<Finish, FinalState>()
    )
    .AddFinalState()
```
> Using _typed style_ here means that Final State is represented by a class, in the example predefined [`FinalState`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Classes/Model/FinalState.cs) class is used.

[`FinalState`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Classes/Model/FinalState.cs) class can be used as a target for typed style Transitions if State Machine contains _just one_ Final State. If there are more Final States, there is an important concern of [State identity](https://github.com/Stateflows/framework/wiki/state-machine-state-identity) to be considered.