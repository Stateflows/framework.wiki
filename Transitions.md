# Overview

Transition is the way to change state of [State Machine](https://github.com/Stateflows/framework/wiki/state-machines).

In general, Transition consists of:
* **Trigger**, type of [Event](https://github.com/Stateflows/framework/wiki/events) that activates Transition,
* **Source**, a [State](https://github.com/Stateflows/framework/wiki/states) that transition is coming from,
* **Target**, a [State](https://github.com/Stateflows/framework/wiki/states) that transition is coming to,
* **Guard**, logic that decides if Transition should happen,
* **Effect**, logic that is run when Transition happens.

## Types of Transitions

There are three types of Transitions:

1. 'Regular' **[Transition](https://github.com/Stateflows/framework/wiki/transition)** that moves from one [State](https://github.com/Stateflows/framework/wiki/states) to another,
2. **[Internal Transition](https://github.com/Stateflows/framework/wiki/internal-transition)** that has no Target [State](https://github.com/Stateflows/framework/wiki/states),
3. **[Default Transition](https://github.com/Stateflows/framework/wiki/default-transition)** that has no explicit Trigger [Event](https://github.com/Stateflows/framework/wiki/events).

> Transitions are always defined on the level of Source [State](https://github.com/Stateflows/framework/wiki/states).

Single [State](https://github.com/Stateflows/framework/wiki/states) can have multiple Transitions triggered by various [Event](https://github.com/Stateflows/framework/wiki/events) types. Moreover, there can be multiple Transitions triggered by the same [Event](https://github.com/Stateflows/framework/wiki/events) type.

# Definition

UML notation of Transition:
```mermaid
stateDiagram-v2
Source --> Target : Trigger [Guard] / Effect
```

Equivalent Stateflows notation of Transition:
## Lambda style
```csharp
    /* fragment of State Machine definition */
    .AddState("Source", b => b
        .AddTransition<Trigger>("Target", b => b
            .AddGuard(async c => true)
            .AddEffect(async c => {})
        )
    )
    .AddState("Target")
```
> Using _lambda style_ means that logic parts within Transition (Guard, Effect) are implemented directly in State Machine as lambdas.

## Typed style
```csharp
    /* fragment of State Machine definition */
    .AddState<Source>(b => b
        .AddTransition<Trigger, TriggerTransition, Target>()
    )
    .AddState<Target>()
```

> Using _typed style_ means that logic parts within Transition (Guard, Effect) are implemented as separate classes and referenced using typed overloads of `Add*` methods.


## Logic

There are two places where logic can be injected into Transition of any type, both optional:

1. [Guard](https://github.com/Stateflows/framework/wiki/guards):
   - determines if Transition should happen,
   - must return bool value,
   - lack of Guard on Transition means that there is an implicit true-returning Guard,
   - should not cause any side effect,
   - can be called multiple times on multiple Transitions, even the ones which won't eventually happen.
2. [Effect](https://github.com/Stateflows/framework/wiki/effects):
   - is called when Transition happens, after OnExit of Source State and before OnEntry of Target State,
   - can cause side effects.

The way of adding logic to Transition varies depending on used declaration style. For more details, refer to [Guards](https://github.com/Stateflows/framework/wiki/guards) or [Effects](https://github.com/Stateflows/framework/wiki/effects), respectively.

# Evaluation

Topic is explained in [Evaluation of Transitions](https://github.com/Stateflows/framework/wiki/evaluation-of-transitions).