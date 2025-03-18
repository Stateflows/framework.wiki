# Overview

State represents stable configuration of [State Machine](https://github.com/Stateflows/framework/wiki/state-machines).

In general, State consist of:

* **Name**, uniquely identifying State within State Machine,
* **Parent State**, if State is a substate of [Composite State](https://github.com/Stateflows/framework/wiki/composite-state) or [Orthogonal State](https://github.com/Stateflows/framework/wiki/orthogonal-state),
* **OnEntry**, logic that is executed when State is entered,
* **OnExit**, logic that is executed when State is exited,
* **OnInitialize**, logic that is executed when State is initialized (Composite and Orthogonal States only),
* **OnFinalize**, logic that is executed when State is finalized (Composite and Orthogonal States only),
* Set of **outgoing [Transitions](https://github.com/Stateflows/framework/wiki/transitions)**.


## Types of States

There are four types of States:

1. Simple **[State](https://github.com/Stateflows/framework/wiki/state)** that can have any number of outgoing [Transitions](https://github.com/Stateflows/framework/wiki/transitions),
2. **[Composite State](https://github.com/Stateflows/framework/wiki/composite-state)** that can have any number of outgoing [Transitions](https://github.com/Stateflows/framework/wiki/transitions) and any number of [States](https://github.com/Stateflows/framework/wiki/states) (called its **substates**) having their own [Transitions](https://github.com/Stateflows/framework/wiki/transitions),
3. **[Orthogonal State](https://github.com/Stateflows/framework/wiki/orthogonal-state)** that is similar to [Composite State](https://github.com/Stateflows/framework/wiki/composite-state), but its substates are grouped in any number of [Regions](https://github.com/Stateflows/framework/wiki/transitions) that are considered **orthogonal / parallel**,
4. **[Final State](https://github.com/Stateflows/framework/wiki/final-state)** that marks the end of State's flow and can't have any outgoing [Transitions](https://github.com/Stateflows/framework/wiki/transitions) nor **OnEntry / OnExit** logic.

# Definition


UML notation of two States connected by Transition:
```mermaid
stateDiagram-v2
SourceState --> TargetState
```
Equivalent Stateflows notation of States:
## Lambda style
```csharp
    /* fragment of State Machine definition */
    .AddState("SourceState", b => b
        .AddDefaultTransition("TargetState")
    )
    .AddState("TargetState")
```

> Using _lambda style_ means that States are represented by string names passed as parameters to `Add*State` methods.

## Typed style
```csharp
    /* fragment of State Machine definition */
    .AddState<SourceState>(b => b
        .AddDefaultTransition<TargetState>()
    )
    .AddState<TargetState>()
```

> Using _typed style_ means that States are represented by classes that are referenced in typed overloads of `Add*State` methods. Such classes must implement proper interfaces - refer to detailed description of [State](https://github.com/Stateflows/framework/wiki/state), [Composite State](https://github.com/Stateflows/framework/wiki/composite-state) or [Orthogonal State](https://github.com/Stateflows/framework/wiki/orthogonanstate) for more.


## Logic

There are two places where logic can be injected into State (except Final State), both optional:

1. [OnEntry](https://github.com/Stateflows/framework/wiki/onEntry):
   - is called whenever State is entered,
   - can cause side effects.
2. [OnExit](https://github.com/Stateflows/framework/wiki/onExit):
   - is called whenever State is exited,
   - can cause side effects.

The way of adding logic to States varies depending on used declaration style. For more details, refer to [OnEntry](https://github.com/Stateflows/framework/wiki/onEntry) or [OnExit](https://github.com/Stateflows/framework/wiki/onExit), respectively.

For [Composite](https://github.com/Stateflows/framework/wiki/composite-state) and [Orthogonal States](https://github.com/Stateflows/framework/wiki/orthogonal-state), there are two additional logic units:

1. [OnInitialize](https://github.com/Stateflows/framework/wiki/onInitialize):
   - is called whenever initial substate within [Composite State](https://github.com/Stateflows/framework/wiki/composite-state) / [Orthogonal State](https://github.com/Stateflows/framework/wiki/composite-state)'s [Region](https://github.com/Stateflows/framework/wiki/regions) is entered,
   - can cause side effects.
2. [OnFinalize](https://github.com/Stateflows/framework/wiki/onFinalize):
   - is called whenever [Final State](https://github.com/Stateflows/framework/wiki/final-state) within [Composite State](https://github.com/Stateflows/framework/wiki/composite-state) / [Orthogonal State](https://github.com/Stateflows/framework/wiki/composite-state)'s [Region](https://github.com/Stateflows/framework/wiki/regions) is reached,
   - can cause side effects.

## Deferring Events

Each State, regardless of its type, can defer any number of [Events](https://github.com/Stateflows/framework/wiki/events).

Deferring an [Event](https://github.com/Stateflows/framework/wiki/events) means that whenever State Machine [Behavior](https://github.com/Stateflows/framework/wiki/behavior) receives an [Event](https://github.com/Stateflows/framework/wiki/events) which is not consumed in current configuration of States (there are no [Transitions](https://github.com/Stateflows/framework/wiki/transitions) triggered by this Event), Event instance is serialized and stored for future use. When State Machine instance changes current configuration of States, Stateflows checks if there are any stored Events that are no longer deferred and if it is the case, immediately dispatches them to this Behavior instance.

Event can be deferred using `AddDeferredEvent<TEvent>()` method on the level of State:
```csharp
    /* fragment of State Machine definition */
    .AddState("SourceState", b => b
        .AddDeferredEvent<TargetState>()
    )
```


> State cannot defer an Event which is triggering any of its Transitions.