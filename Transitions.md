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
When [Event](https://github.com/Stateflows/framework/wiki/events) is sent to [State Machine](https://github.com/Stateflows/framework/wiki/state-machines), Stateflows finds all Transitions triggered with this Event's type in current  [State](https://github.com/Stateflows/framework/wiki/states)'s stack. Guards of these Transitions are then evaluated, one by one, and first Transition which Guard returns `true` is fired. That causes Source [State](https://github.com/Stateflows/framework/wiki/states) to exit, Transition Effect is run, then Target [State](https://github.com/Stateflows/framework/wiki/states) is entered.

> Note that *[Internal Transition](https://github.com/Stateflows/framework/wiki/internal-transition)* doesn't cause *Source [State](/states)* to exit nor *Target [State](https://github.com/Stateflows/framework/wiki/states)* to enter.

```mermaid
stateDiagram-v2
Source : Source<br/>/onExit
Source --> Target1 : Event1 [Guard1] / Effect2
Source --> Target2 : Event1 [Guard2] / Effect2
Target1 : Target1<br/>/onEntry
Target2 : Target2<br/>/onEntry
```
Let's consider above example:
 1. Current State of a State Machine is `Source`,
 2. Event `Event1` is sent to a State Machine,
 3. `Guard1` is evaluated, returns `false`,
 4. `Guard2` is evaluated, returns `true`,
 5. `Source`'s `onExit` is called,
 6. `Effect2` is called,
 7. `Target2`'s `onEntry` is called,
 8. Execution is complete with `Target2` as new current State of a State Machine.

## Else Transitions
When State contains multiple Transitions with various Guards, sometimes it is handy to use Else Transition - a Guard-less Transition which is fired when all other Transitions with the same Trigger fail to fire. Such Transition can be considered a fallback from all of these Transitions.

```mermaid
stateDiagram-v2
Source : Source<br/>/onExit
Source --> Target1 : Event1 [Guard1] / Effect2
Source --> Target2 : Event1 [Guard2] / Effect2
Source --> Target3 : Event1 [else] / Effect3
Target1 : Target1<br/>/onEntry
Target2 : Target2<br/>/onEntry
Target3 : Target3<br/>/onEntry
```
Let's consider above example:
 1. Current State of a State Machine is `Source`,
 2. Event `Event1` is sent to a State Machine,
 3. `Guard1` is evaluated, returns `false`,
 4. `Guard2` is evaluated, returns `false`,
 5. `Source`'s `onExit` is called,
 6. `Effect3` is called,
 7. `Target3`'s `onEntry` is called,
 8. Execution is complete with `Target3` as new current State of a State Machine.

> Else-ness of *Transition* is based on a *Trigger* type, not *Transition* type!

## Nested States

Transitions defined on a higher nesting level of States structure are evaluated **before** more lower nesting level Transitions.
```mermaid
stateDiagram-v2
state State1 {
	Substate1 : Substate1<br/>/onExit
	Substate2 : Substate2<br/>/onEntry
	Substate1 --> Substate2 : Event1 / Effect1
}
State1 --> State2 : Event1
```
Let's consider above example:
 1. Current States of a State Machine are `State1` / `Substate1`,
 2. Event `Event1` is sent to a State Machine,
 3. Both available Transitions are Triggered by `Event1`, but inner Transition has precedence over outer Transition,
 4. `Substate1`'s `onExit` is called,
 5. `Effect1` is called,
 6. `Substate2`'s `onEntry` is called,
 7. Execution is complete with `State1` / `Substate2` as new current States of a State Machine.