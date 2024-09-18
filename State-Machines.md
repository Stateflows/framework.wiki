State Machine is a Behavior type that is build on a concept of [UML State Machine](https://www.uml-diagrams.org/state-machine-diagrams.html).

State Machine consists of:

1. [States](https://github.com/Stateflows/framework/wiki/states) that are representing **stable configurations** of State Machine (current state),
2. [Transitions](https://github.com/Stateflows/framework/wiki/transitions) that are connecting States and representing the way to **change** current state of State Machine.

States can be nested via [Composite States](https://github.com/Stateflows/framework/wiki/composite-state), creating tree-like structure. Current state of State Machine is represented by **stack** of States that are currently active.