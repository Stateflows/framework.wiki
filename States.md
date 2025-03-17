# Overview

State represents stable configuration of [State Machine](https://github.com/Stateflows/framework/wiki/state-machines).

In general, State consist of:

* **Name**, uniquely identifying State within State Machine,
* **Parent State**, if State is a substate of [Composite State](https://github.com/Stateflows/framework/wiki/composite-state) or [Orthogonal State](https://github.com/Stateflows/framework/wiki/orthogonal-state),
* **OnEntry**, logic that is executed when State is entered,
* **OnExit**, logic that is executed when State is exited,
* Set of **outgoing [Transitions](https://github.com/Stateflows/framework/wiki/transitions)**.

# Definition