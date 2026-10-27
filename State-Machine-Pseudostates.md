# Pseudostates

Pseudostate, unlike [State](https://github.com/Stateflows/framework/wiki/state-machine-states), does not represent stable configuration of [State Machine](https://github.com/Stateflows/framework/wiki/state-machines). Pseudostates are used to control the flow of [Transitions](https://github.com/Stateflows/framework/wiki/state-machine-transitions) connecting [States](https://github.com/Stateflows/framework/wiki/state-machine-states).

In general, Pseudostate consist of:

* **Name**, uniquely identifying Pseudostate within State Machine,
* **Parent State**, if Pseudostate is a child element of [Composite State](https://github.com/Stateflows/framework/wiki/state-machine-composite-state) or [Orthogonal State](https://github.com/Stateflows/framework/wiki/state-machine-orthogonal-state),
* Set of **outgoing [Transitions](https://github.com/Stateflows/framework/wiki/state-machine-transitions)**.

## Types of Pseudostates

Stateflows supports five types of Pseudostates:

1. **[Choice](https://github.com/Stateflows/framework/wiki/state-machine-choice)** that allows to build _dynamic_ [Transitions](https://github.com/Stateflows/framework/wiki/state-machine-transitions) chains, where Transitions are traversed sequentialy and their Guards are evaluated _after_ previous Transition Effect is invoked,
2. **[Junction](https://github.com/Stateflows/framework/wiki/state-machine-junction)** that allows to build _static_ [Transitions](https://github.com/Stateflows/framework/wiki/state-machine-transitions) chains, where all Transition Guards are evaluated (and must return `true`) _before_ any Transition Effect is invoked,
3. **[Fork](https://github.com/Stateflows/framework/wiki/state-machine-fork)** that allows to enter multiple States (located in different [Regions](https://github.com/Stateflows/framework/wiki/state-machine-regions) of [Orthogonal State](https://github.com/Stateflows/framework/wiki/state-machine-orthogonal-state)) at once,
4. **[Join](https://github.com/Stateflows/framework/wiki/state-machine-join)** that allows to leave multiple States (located in different [Regions](https://github.com/Stateflows/framework/wiki/state-machine-regions) of [Orthogonal State](https://github.com/Stateflows/framework/wiki/state-machine-orthogonal-state)) at once,
5. **[History](https://github.com/Stateflows/framework/wiki/state-machine-history)** that restores the most recently active state configuration of its containing region when a transition targets it.

History is declared inside a composite state or an orthogonal state's region with `AddHistory()`. It is an entry point rather than a stable State. See [History Pseudostate](https://github.com/Stateflows/framework/wiki/state-machine-history) for restoration behavior and default entry paths. Event deferral is a separate State feature, declared with `AddDeferredEvent<TEvent>()`; it is covered in [In-State Event Deferrals](https://github.com/Stateflows/framework/wiki/state-machine-deferring-events).