# Transitions

Transition is the way to change state of [State Machine](https://github.com/Stateflows/framework/wiki/state-machines).

In general, Transition consists of:
* **Trigger**, type of [Event](https://github.com/Stateflows/framework/wiki/events) that activates Transition,
* **Source**, a [State](https://github.com/Stateflows/framework/wiki/state-machine-states) that transition is coming from,
* **Target**, a [State](https://github.com/Stateflows/framework/wiki/state-machine-states) that transition is coming to,
* **Guard**, logic that decides if Transition should happen,
* **Effect**, logic that is run when Transition happens.

## Types of Transitions

There are three types of Transitions:

1. 'Regular' **[Transition](https://github.com/Stateflows/framework/wiki/state-machine-transition)** that moves from one [State](https://github.com/Stateflows/framework/wiki/state-machine-states) to another,
2. **[Internal Transition](https://github.com/Stateflows/framework/wiki/state-machine-internal-transition)** that has no Target [State](https://github.com/Stateflows/framework/wiki/state-machine-states),
3. **[Default Transition](https://github.com/Stateflows/framework/wiki/state-machine-default-transition)** that has no explicit Trigger [Event](https://github.com/Stateflows/framework/wiki/events).

> Transitions are always defined on the level of Source [State](https://github.com/Stateflows/framework/wiki/state-machine-states).

Single [State](https://github.com/Stateflows/framework/wiki/state-machine-states) can have multiple Transitions triggered by various [Event](https://github.com/Stateflows/framework/wiki/events) types. Moreover, there can be multiple Transitions triggered by the same [Event](https://github.com/Stateflows/framework/wiki/events) type.

## Definition

UML notation of Transition:
```mermaid
stateDiagram-v2
Source --> Target : Trigger [Guard] / Effect
```

Equivalent Stateflows notation of Transition:
### Lambda style
Definition fragment (inside the builder callback):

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

### Typed style
Definition fragment (inside the builder callback):

```csharp
    /* fragment of State Machine definition */
    .AddState<Source>(b => b
        .AddTransition<Trigger, TriggerTransition, Target>()
    )
    .AddState<Target>()
```

> Using _typed style_ means that logic parts within Transition (Guard, Effect) are implemented as separate classes and referenced using typed overloads of `Add*` methods.

## Structural event triggers

A transition can also match a registered structural event by name instead of a CLR event type. Register the event definition with `AddEvents`, then use the string overload of `AddTransition`. Its guard and effect receive `StructuralEvent`; read defined fields through `Get<T>("fieldName")`.

```csharp
using Stateflows.Common;
using Stateflows.Events;

builder.AddEvents(events => events
    .AddEvent("submit-order", e => e
        .AddField("orderId", FieldType.String)
        .AddField("quantity", FieldType.Int32)));

// In a State Machine definition:
.AddInitialState("Waiting", state => state
    .AddTransition("submit-order", "Accepted", transition => transition
        .AddGuard(c => c.Event.Get<int>("quantity") > 0)))
.AddState("Accepted")
```

The `eventName` must match the registered definition and the name on the event sent to the State Machine. The structural overload is not the generic `AddTransition<TEvent>` overload: its callback event is `StructuralEvent`. See [Events](https://github.com/Stateflows/framework/wiki/events) for field definitions, event creation, validation, and structural requests.

The corresponding string-name variants are also available for internal and else transitions: `AddInternalTransition(eventName, ...)`, `AddElseTransition(eventName, targetStateName, ...)`, and `AddElseInternalTransition(eventName, ...)`. As with the regular transition, their callbacks use `StructuralEvent`.

## Exception triggers

State Machine exceptions that are not acknowledged by an `IStateMachineExceptionHandler` are sent back to that State Machine as events. A transition can handle one by using the exception type as its trigger:

```csharp
.AddState("Working", state => state
    .AddTransition<IOException>("Failed"))
.AddState("Failed");
```

Exception triggers match the declared exception type and its derived types. For example, an `IOException` transition also matches a `FileNotFoundException`. This polymorphic matching is enabled automatically for exception-triggered transitions; do not assume it for ordinary event triggers. See [State Machine exception handling](https://github.com/Stateflows/framework/wiki/state-machines#exception-handling) for the exception-handler-before-event-routing order and the important distinction that routing an exception does not undo the failure of the original execution.

## Else transitions

An else transition is a fallback among competing transitions in the same trigger-selection group. It is enabled only when the other candidate transitions for that group are not enabled. On a Choice or Junction, it is a default transition with no event trigger. A State can also define an event-triggered fallback with `AddElseTransition<TEvent>` or `AddElseInternalTransition<TEvent>`; these are considered when that event is processed.

```csharp
.AddChoice("RouteOrder", choice => choice
    .AddTransition("Ship", transition => transition
        .AddGuard(async context => true))
    .AddElseTransition("Review"))
```

For a state-level event fallback:

```csharp
public sealed record Approve(bool IsValid);
```

The following fragment belongs inside the relevant method or builder callback:

```csharp
.AddState("Pending", state => state
    .AddTransition<Approve>("Approved", transition => transition
        .AddGuard(async context => context.Event.IsValid))
    .AddElseTransition<Approve>("Review"))
```

String-name overloads also support structural event names; see [Structural Event Triggers](https://github.com/Stateflows/framework/wiki/state-machine-transitions#structural-event-triggers). Else-transition evaluation and priority are covered in [Evaluation of Transitions](https://github.com/Stateflows/framework/wiki/state-machine-evaluation-of-transitions).

## Logic

There are two places where logic can be injected into Transition of any type, both optional:

1. Guard:
   - determines if Transition should happen,
   - must return bool value,
   - lack of Guard on Transition means that there is an implicit true-returning Guard,
   - should not cause any side effect,
   - can be called multiple times on multiple Transitions, even the ones which won't eventually happen.
2. Effect:
   - is called when Transition happens, after OnExit of Source State and before OnEntry of Target State,
   - can cause side effects.

The way of adding logic to a Transition varies depending on the declaration style; the examples above show lambda and typed forms.

## Evaluation

Topic is explained in [Evaluation of Transitions](https://github.com/Stateflows/framework/wiki/state-machine-evaluation-of-transitions).