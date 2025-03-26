# Overview

Region is a container for [States](https://github.com/Stateflows/framework/wiki/states) and [Pseudostates](https://github.com/Stateflows/framework/wiki/pseudostates) with their outgoing [Transitions](https://github.com/Stateflows/framework/wiki/transitions).

Regions may be added implicitly or explicitly depending of the context:

- each [State Machine](https://github.com/Stateflows/framework/wiki/state-machines) has an implicit Region at its root - there is no need to add it in the code,
- each [Composite State](https://github.com/Stateflows/framework/wiki/composite-state) has an implicit Region as a child element - there is no need to add it in the code,
- each [Orthogonal State](https://github.com/Stateflows/framework/wiki/composite-state) can have multiple explicit Regions as a child elements, each Region must be added in the code using `AddRegion()` method.

By using [Composite](https://github.com/Stateflows/framework/wiki/composite-state) and [Orthogonal](https://github.com/Stateflows/framework/wiki/composite-state) States, Regions can be nested, efectively creating **hierarchy of Regions**. This hierarchy is crucial when [Transitions evaluation priority](https://github.com/Stateflows/framework/wiki/evaluation-of-transitions#nested-states) is considered.

[Transitions](https://github.com/Stateflows/framework/wiki/transitions) sourced within a Region can target a [State](https://github.com/Stateflows/framework/wiki/states) or [Pseudostate](https://github.com/Stateflows/framework/wiki/pseudostates) in another Region.