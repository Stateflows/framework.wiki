# Overview

Pseudostate, unlike [State](https://github.com/Stateflows/framework/wiki/states), does not represent stable configuration of [State Machine](https://github.com/Stateflows/framework/wiki/state-machines). Pseudostates are used to control the flow of [Transitions](https://github.com/Stateflows/framework/wiki/transitions) connecting [States](https://github.com/Stateflows/framework/wiki/states).

In general, Pseudostate consist of:

* **Name**, uniquely identifying Pseudostate within State Machine,
* **Parent State**, if Pseudostate is a child element of [Composite State](https://github.com/Stateflows/framework/wiki/composite-state) or [Orthogonal State](https://github.com/Stateflows/framework/wiki/orthogonal-state),
* Set of **outgoing [Transitions](https://github.com/Stateflows/framework/wiki/transitions)**.

## Types of Pseudostates

There are four types of Pseudostates:

1. **[Choice](https://github.com/Stateflows/framework/wiki/choice)** that allows to build _dynamic_ [Transitions](https://github.com/Stateflows/framework/wiki/transitions) chains, where Transitions are traversed sequentialy and their Guards are evaluated _after_ previous Transition Effect is invoked,
2. **[Junction](https://github.com/Stateflows/framework/wiki/junction)** that allows to build _static_ [Transitions](https://github.com/Stateflows/framework/wiki/transitions) chains, where all Transition Guards are evaluated (and must return `true`) _before_ any Transition Effect is invoked,
3. **[Fork](https://github.com/Stateflows/framework/wiki/fork)** that allows to enter multiple States (located in different [Regions](https://github.com/Stateflows/framework/wiki/regions) of [Orthogonal State](https://github.com/Stateflows/framework/wiki/orthogonal-state)) at once,
4. **[Join](https://github.com/Stateflows/framework/wiki/join)** that allows to leave multiple States (located in different [Regions](https://github.com/Stateflows/framework/wiki/regions) of [Orthogonal State](https://github.com/Stateflows/framework/wiki/orthogonal-state)) at once.