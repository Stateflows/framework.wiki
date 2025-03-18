# Overview

Composite State represents stable configuration of [State Machine](https://github.com/Stateflows/framework/wiki/state-machines) that also contains its own set of States (referred to as its **substates**). Composite State is the way to introduce **State nesting** concept to defined State Machine.

> Composite State can be seen as [Orthogonal State](https://github.com/Stateflows/framework/wiki/orthogonal-state) with exactly one [Region](https://github.com/Stateflows/framework/wiki/regions) - no orthogonality (parallelism), just nesting of States.

Composite State consist of:

* **Name**, uniquely identifying State within State Machine,
* **Parent State**, if State is a substate of [Composite State](https://github.com/Stateflows/framework/wiki/composite-state) or [Orthogonal State](https://github.com/Stateflows/framework/wiki/orthogonal-state),
* **OnEntry**, logic that is executed when State is entered,
* **OnExit**, logic that is executed when State is exited,
* **OnInitialize**, logic that is executed when State is initialized,
* **OnFinalize**, logic that is executed when State is finalized,
* Set of **outgoing [Transitions](https://github.com/Stateflows/framework/wiki/transitions)**.
* Set of **[States](https://github.com/Stateflows/framework/wiki/states)** with their outgoing Transitions.


# Definition


In UML, Composite State is represented by rounded rectangle that is also a container for other States:
```mermaid
stateDiagram-v2
state CompositeState {
  direction LR
  Substate1 --> Substate2
}
```
Composite State may also contain one initial pseudostate:
```mermaid
stateDiagram-v2
state CompositeState {
  direction LR
  [*] --> Substate
}
```

Equivalent Stateflows notation of States:
## Lambda style
```csharp
    /* fragment of State Machine definition */
    .AddCompositeState("CompositeState", b => b
        .AddOnEntry(async c => /* logic here */)
        .AddOnExit(async c => /* logic here */)

        .AddInitialState("Substate")
    )
```

> Using _lambda style_ here means that State is referred by string name and each bit of State logic is implemented as lambda function passed as parameters to `AddOn*` methods in State definition.

## Typed style
```csharp
    public class CompositeState : ICompositeStateEntry, ICompositeStateExit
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

    public class Substate : IState
    { }

    /* fragment of State Machine definition */
    .AddState<CompositeState>(b => b
        .AddInitialState<Substate>()
    )
```
> Using _typed style_ here means that State is a class that is referenced in typed overloads of `AddOn*` methods in State Machine definition.

Class can be used as Composite State if it implements at least one interface from `ICompositeState*` family:
- [`ICompositeState`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/ICompositeState.cs#L6) - simply represents Composite State,
- [`ICompositeStateEntry`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/ICompositeState.cs#L9) - represents Composite State with OnEntry logic implemented as `OnEntryAsync()` method,
- [`ICompositeStateExit`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/ICompositeState.cs#L12) - represents Composite State with OnExit logic implemented as `OnExitAsync()` method,
- [`ICompositeStateInitialization`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/ICompositeState.cs#L15) - represents Composite State with OnInitialize logic implemented as `OnInitializeAsync()` method,
- [`ICompositeStateFinalization`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/ICompositeState.cs#L20) - represents Composite State with OnFinalize logic implemented as `OnFinalizeAsync()` method,
- [`ICompositeStateDefinition`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Interfaces/Model/ICompositeState.cs#L25) - represents Composite State with additional `Build()` method that allows to extend its definition, for example to define Transitions within State class.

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
This technique enables reusing of State's logic, but there is an important concern of _State identity_ to be considered.

# State identity

State is uniquely represented within State Machine by string name. That rule applies to all States, defined both styles - lambda and typed. Both definition styles can interact freely, but it is important for States to be referred to (as Transition targets) by a proper name.

> Important!<br/><br/>
> If you are using multiple classes that are implementing different parts of State's logic, you must remember which one is _actually_ representing the State - the one used in `AddState<>()` method. Classes referenced in `AddOnEntry<>()` / `AddOnExit<>()` methods calls are not considered States that can be referred as Transition targets.

In lambda-style definition, State name is given explicitly. In typed-style definition, State class' full name is used as State name by default. This can be overriden by using explicit name for typed States:

```csharp
    public class TypedState : IState
    { }

    public class StringNamedState : IState
    { }

    /* fragment of State Machine definition */
    .AddState<SimpleState>(b => b
        .AddDefaultTransition("stringNamed")
    )

    // this State is identified as "stringNamed", so this string name must be used in above Transition
    .AddState<StringNamedState>("stringNamed")
```

Sometimes it may become handy to refer to typed States by string. In such cases, following technique should be used:
```csharp
    public class TypedState : IState
    { }

    /* fragment of State Machine definition */
    .AddState("lambdaState", b => b

        // to obtain name that identifies TypedState, State<T>.Name should be used
        .AddDefaultTransition(State<TypedState>.Name)

        // ...this is possible also for State types available as value
        .AddDefaultTransition(State.GetName(typeof(TypedState))
    )
    .AddState<TypedState>()
```