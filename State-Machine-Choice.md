# Choice

Choice is a type of [Pseudostate](https://github.com/Stateflows/framework/wiki/state-machine-pseudostates) used in [State Machines](https://github.com/Stateflows/framework/wiki/state-machines) to model conditional branching. It allows the State Machine to evaluate multiple conditions and transition to different target states based on those conditions.

All [Transitions](https://github.com/Stateflows/framework/wiki/state-machine-transitions) coming out from Choice are [Default Transitions](https://github.com/Stateflows/framework/wiki/state-machine-default-transition) - they are not explicitly triggered by an [Event](https://github.com/Stateflows/framework/wiki/events).

As Choice is a Pseudostate and not a [State](https://github.com/Stateflows/framework/wiki/state-machine-states), a State Machine cannot stop its flow on it. Add an outgoing [else transition](https://github.com/Stateflows/framework/wiki/state-machine-transitions#else-transitions) when the model requires a fallback if no guarded branch is enabled.

## Definition

In UML, a Choice pseudostate is represented by a diamond shape with multiple outgoing transitions:

```mermaid
stateDiagram-v2
state Choice <<choice>>
[*] --> InitialState
InitialState --> Choice : TriggerEvent
Choice --> State1 : [condition1]
Choice --> State2 : [condition2]
Choice --> State3 : [else]
```

Equivalent Stateflows notation of a Choice pseudostate:

### Lambda style

Definition fragment (inside the builder callback):

```csharp
    /* fragment of State Machine definition */
    .AddInitialState("InitialState", b => b
        .AddTransition<TriggerEvent>("Choice")
    )
    .AddChoice("Choice", b => b
        .AddTransition("State1", b => b
            .AddGuard(c => true)
        )
        .AddTransition("State2", b => b
            .AddGuard(c => false)
        )
        .AddElseTransition("State3")
    )
    .AddState("State1")
    .AddState("State2")
    .AddState("State3")
```

If there is just one Choice in State Machine, shortened notation with default name can be used:
### Unnamed pseudostate shorthand
Definition fragment (inside the builder callback):

```csharp
    /* fragment of State Machine definition */
    .AddInitialState("InitialState", b => b
        .AddTransition<TriggerEvent>(Choice.Name)
    )
    .AddChoice(b => b // no name provided here, default name is used
        .AddTransition("State1", b => b
            .AddGuard(c => true)
        )
        .AddTransition("State2", b => b
            .AddGuard(c => false)
        )
        .AddElseTransition("State3")
    )
    .AddState("State1")
    .AddState("State2")
    .AddState("State3")
```

> Using _lambda style_ means that the Choice Pseudostate and its Transitions are defined using string names and lambda functions for conditions.

### Typed style

```csharp
    public class ChoiceCondition1 : IDefaultTransitionGuard
    {
        public Task<bool> GuardAsync()
        {
            return Task.FromResult(true);
        }
    }

    public class ChoiceCondition2 : IDefaultTransitionGuard
    {
        public Task<bool> GuardAsync()
        {
            return Task.FromResult(false);
        }
    }

```

Definition fragment (inside the builder callback):

```csharp
    /* fragment of State Machine definition */
    .AddInitialState<InitialState>(b => b
        .AddTransition<TriggerEvent, Choice>()
    )
    .AddChoice(b => b
        .AddTransition<ChoiceCondition1, State1>()
        .AddTransition<ChoiceCondition2, State2>()
        .AddElseTransition<State3>()
    )
    .AddState<State1>()
    .AddState<State2>()
    .AddState<State3>()
```
> Using _typed style_ here means that Choice Pseudostate is represented by a class, in the example predefined [`Choice`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Classes/Model/Choice.cs) class is used.

[`Choice`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/StateMachines/Classes/Model/Choice.cs) class can be used as a target for typed style Transitions if State Machine contains _just one_ Choice. If there are more Choices, there is an important concern of [State identity](https://github.com/Stateflows/framework/wiki/state-machine-state-identity) to be considered.