# States

State represents stable configuration of [State Machine](https://github.com/Stateflows/framework/wiki/state-machines).

In general, a State consists of:

* **Name**, uniquely identifying State within State Machine,
* **Parent State**, if State is a substate of [Composite State](https://github.com/Stateflows/framework/wiki/state-machine-composite-state) or [Orthogonal State](https://github.com/Stateflows/framework/wiki/state-machine-orthogonal-state),
* **OnEntry**, logic that is executed when a State is entered,
* **OnExit**, logic that is executed when a State is exited,
* **OnInitialize**, logic that is executed when a composite or orthogonal State initializes its child configuration,
* **OnFinalize**, logic that is executed when a composite or orthogonal State reaches its final configuration,
* Set of **outgoing [Transitions](https://github.com/Stateflows/framework/wiki/state-machine-transitions)**.


## Types of States

There are four types of States:

1. Simple **[State](https://github.com/Stateflows/framework/wiki/state-machine-state)** that can have any number of outgoing [Transitions](https://github.com/Stateflows/framework/wiki/state-machine-transitions),
2. **[Composite State](https://github.com/Stateflows/framework/wiki/state-machine-composite-state)** that can have any number of outgoing [Transitions](https://github.com/Stateflows/framework/wiki/state-machine-transitions) and any number of [States](https://github.com/Stateflows/framework/wiki/state-machine-states) (called its **substates**) having their own [Transitions](https://github.com/Stateflows/framework/wiki/state-machine-transitions),
3. **[Orthogonal State](https://github.com/Stateflows/framework/wiki/state-machine-orthogonal-state)** that is similar to [Composite State](https://github.com/Stateflows/framework/wiki/state-machine-composite-state), but its substates are grouped in any number of [Regions](https://github.com/Stateflows/framework/wiki/state-machine-regions) that are considered **orthogonal / parallel**,
4. **[Final State](https://github.com/Stateflows/framework/wiki/state-machine-final-state)** that marks the end of State's flow and can't have any outgoing [Transitions](https://github.com/Stateflows/framework/wiki/state-machine-transitions) nor **OnEntry / OnExit** logic.

## Definition


UML notation of two States connected by Transition:
```mermaid
stateDiagram-v2
SourceState --> TargetState
```
Equivalent Stateflows notation of States:
### Lambda style
Definition fragment (inside the builder callback):

```csharp
    /* fragment of State Machine definition */
    .AddState("SourceState", b => b
        .AddDefaultTransition("TargetState")
    )
    .AddState("TargetState")
```

> Using _lambda style_ means that States are represented by string names passed as parameters to `Add*State` methods.

### Typed style
Definition fragment (inside the builder callback):

```csharp
    /* fragment of State Machine definition */
    .AddState<SourceState>(b => b
        .AddDefaultTransition<TargetState>()
    )
    .AddState<TargetState>()
```

> Using _typed style_ means that States are represented by classes referenced in typed overloads of `Add*State` methods. Such classes must implement the appropriate interfaces; see [State](https://github.com/Stateflows/framework/wiki/state-machine-state), [Composite State](https://github.com/Stateflows/framework/wiki/state-machine-composite-state), and [Orthogonal State](https://github.com/Stateflows/framework/wiki/state-machine-orthogonal-state).


## Logic

There are two places where logic can be injected into State (except Final State), both optional:

1. [OnEntry](https://github.com/Stateflows/framework/wiki/state-machine-state#entry-and-exit-actions):
   - is called whenever State is entered,
   - can cause side effects.
2. [OnExit](https://github.com/Stateflows/framework/wiki/state-machine-state#entry-and-exit-actions):
   - is called whenever State is exited,
   - can cause side effects.

The way of adding logic to States varies by declaration style; examples are available on the [State](https://github.com/Stateflows/framework/wiki/state-machine-state#entry-and-exit-actions) page.

For [Composite](https://github.com/Stateflows/framework/wiki/state-machine-composite-state) and [Orthogonal States](https://github.com/Stateflows/framework/wiki/state-machine-orthogonal-state), there are two additional logic units:

1. [OnInitialize](https://github.com/Stateflows/framework/wiki/state-machine-composite-state#initialization-and-finalization-actions):
   - is called whenever initial substate within [Composite State](https://github.com/Stateflows/framework/wiki/state-machine-composite-state) / [Orthogonal State](https://github.com/Stateflows/framework/wiki/state-machine-orthogonal-state)'s [Region](https://github.com/Stateflows/framework/wiki/state-machine-regions) is entered,
   - can cause side effects.
2. [OnFinalize](https://github.com/Stateflows/framework/wiki/state-machine-composite-state#initialization-and-finalization-actions):
   - is called whenever [Final State](https://github.com/Stateflows/framework/wiki/state-machine-final-state) within [Composite State](https://github.com/Stateflows/framework/wiki/state-machine-composite-state) / [Orthogonal State](https://github.com/Stateflows/framework/wiki/state-machine-orthogonal-state)'s [Region](https://github.com/Stateflows/framework/wiki/state-machine-regions) is reached,
   - can cause side effects.

## Deferring Events

Any State can declare event types to defer with `AddDeferredEvent<TEvent>()`. Matching deferrals are evaluated before normal transition processing; when a deferral guard passes, the event is retained and not offered to transitions in the current configuration. After later event processing, Stateflows reevaluates deferred events and processes a queued event normally once no active state defers it.

Deferrals declared on active ancestors and active states in orthogonal regions also apply. Optional deferral guards can make the decision conditional on the event payload or context. `Completion`, `Finalize`, and time events cannot be deferred. For details and examples, see [In-State Event Deferrals](https://github.com/Stateflows/framework/wiki/state-machine-deferring-events).