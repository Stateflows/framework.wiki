# Orthogonal State

Orthogonal State represents stable configuration of [State Machine](https://github.com/Stateflows/framework/wiki/state-machines) that also contains its own set of States (referred to as its **substates**) grouped in [Regions](https://github.com/Stateflows/framework/wiki/state-machine-regions). Regions owned by Orthogonal State are orthogonal to each other - this means, there can be an active substate in each such Region at the same time. Orthogonal State is the way to introduce both **State nesting** and **orthogonality (parallelism)** concepts to defined State Machine.

> [Composite State](https://github.com/Stateflows/framework/wiki/state-machine-composite-state) can be seen as Orthogonal State with exactly one [Region](https://github.com/Stateflows/framework/wiki/state-machine-regions) - no orthogonality (parallelism), just nesting of States.

Orthogonal State consist of:

* **Name**, uniquely identifying State within State Machine,
* **Parent State**, if State is a substate of [Composite State](https://github.com/Stateflows/framework/wiki/state-machine-composite-state) or [Orthogonal State](https://github.com/Stateflows/framework/wiki/state-machine-orthogonal-state),
* **OnEntry**, logic that is executed when State is entered,
* **OnExit**, logic that is executed when State is exited,
* **OnInitialize**, logic that is executed when State is initialized,
* **OnFinalize**, logic that is executed when State is finalized,
* Set of **outgoing [Transitions](https://github.com/Stateflows/framework/wiki/state-machine-transitions)**.
* Set of **[Regions](https://github.com/Stateflows/framework/wiki/state-machine-regions)** with their States.


## Definition


In UML, Orthogonal State is represented by rounded rectangle with compartments (representing [Regions](https://github.com/Stateflows/framework/wiki/state-machine-regions)) that are containers for other States:
```mermaid
stateDiagram-v2
state Keyboard {
  NumLockOff --> NumLockOn : ToggleNumLock
  NumLockOn --> NumLockOff : ToggleNumLock
--
  CapsLockOff --> CapsLockOn : ToggleCapsLock
  CapsLockOn --> CapsLockOff : ToggleCapsLock
--
  ScrollLockOff --> ScrollLockOn : ToggleScrollLock
  ScrollLockOn --> ScrollLockOff : ToggleScrollLock
}
```
Orthogonal State Regions may also contain one initial pseudostate:
```mermaid
stateDiagram-v2
state Keyboard {
  [*] --> NumLockOff
  NumLockOff --> NumLockOn : ToggleNumLock
  NumLockOn --> NumLockOff : ToggleNumLock
--
  [*] --> CapsLockOff
  CapsLockOff --> CapsLockOn : ToggleCapsLock
  CapsLockOn --> CapsLockOff : ToggleCapsLock
--
  [*] --> ScrollLockOff
  ScrollLockOff --> ScrollLockOn : ToggleScrollLock
  ScrollLockOn --> ScrollLockOff : ToggleScrollLock
}
```

Equivalent Stateflows notation of States:
### Lambda style
Definition fragment (inside the builder callback):

```csharp
    /* fragment of State Machine definition */
    .AddOrthogonalState("Keyboard", b => b
        .AddRegion(b => b
            .AddInitialState("NumLockOff", b => b
                .AddTransition<ToggleNumLock>("NumLockOn")
            )
            .AddState("NumLockOn", b => b
                .AddTransition<ToggleNumLock>("NumLockOff")
            )
        )
        .AddRegion(b => b
            .AddInitialState("CapsLockOff", b => b
                .AddTransition<ToggleCapsLock>("CapsLockOn")
            )
            .AddState("CapsLockOn", b => b
                .AddTransition<ToggleCapsLock>("CapsLockOff")
            )
        )
        .AddRegion(b => b
            .AddInitialState("ScrollLockOff", b => b
                .AddTransition<ToggleScrollLock>("ScrollLockOn")
            )
            .AddState("ScrollLockOn", b => b
                .AddTransition<ToggleScrollLock>("ScrollLockOff")
            )
        )
    )
```

> Using _lambda style_ here means that State is referred to by string name and each bit of State logic is implemented as lambda function passed as parameters to `AddOn*` methods in State definition.

### Typed style
```csharp
    public class Keyboard : IOrthogonalState { }

    public class NumLockOn : IState { }

    public class NumLockOff : IState { }

    public class CapsLockOn : IState { }

    public class CapsLockOff : IState { }

    public class ScrollLockOn : IState { }

    public class ScrollLockOff : IState { }

```

Definition fragment (inside the builder callback):

```csharp
    /* fragment of State Machine definition */
    .AddOrthogonalState<Keyboard>(b => b
        .AddRegion(b => b
            .AddInitialState<NumLockOff>(b => b
                .AddTransition<ToggleNumLock, NumLockOn>()
            )
            .AddState<NumLockOn>(b => b
                .AddTransition<ToggleNumLock, NumLockOff>()
            )
        )
        .AddRegion(b => b
            .AddInitialState<CapsLockOff>(b => b
                .AddTransition<ToggleCapsLock, CapsLockOn>()
            )
            .AddState<CapsLockOn>(b => b
                .AddTransition<ToggleCapsLock, CapsLockOff>()
            )
        )
        .AddRegion(b => b
            .AddInitialState<ScrollLockOff>(b => b
                .AddTransition<ToggleScrollLock, ScrollLockOn>()
            )
            .AddState<ScrollLockOn>(b => b
                .AddTransition<ToggleScrollLock, ScrollLockOff>()
            )
        )
    )
```
> Using _typed style_ here means that State is a class that is referenced in typed overloads of `AddOn*` methods in State Machine definition.

Class can be used as Orthogonal State if it implements at least one interface from `IOrthogonalState*` family:
- [`IOrthogonalState`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/IOrthogonalState.cs#L5) - simply represents Orthogonal State,
- [`IOrthogonalStateEntry`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/IOrthogonalState.cs#L8) - represents Orthogonal State with OnEntry logic implemented as `OnEntryAsync()` method,
- [`IOrthogonalStateExit`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/IOrthogonalState.cs#L11) - represents Orthogonal State with OnExit logic implemented as `OnExitAsync()` method,
- [`IOrthogonalStateInitialization`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/IOrthogonalState.cs#L14) - represents Orthogonal State with OnInitialize logic implemented as `OnInitializeAsync()` method,
- [`IOrthogonalStateFinalization`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/IOrthogonalState.cs#L17) - represents Orthogonal State with OnFinalize logic implemented as `OnFinalizeAsync()` method,
- [`IOrthogonalStateDefinition`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/IOrthogonalState.cs#L20) - represents Orthogonal State with additional `Build()` method that allows to extend its definition, for example to define Transitions and/or Regions within State class.

Creating multiple classes that are implementing different interfaces enables reusing of State's logic, but there is an important concern of [State identity](https://github.com/Stateflows/framework/wiki/state-machine-state-identity) to be considered.