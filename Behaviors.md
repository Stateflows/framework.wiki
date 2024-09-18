Core concept of Stateflows framework is **Behavior**: piece of **executable logic** which is **addressable**, has its own **persistent state** and can be interacted with by **[Events](https://github.com/Stateflows/framework/wiki/events)** sent to it and received from it.

Stateflows provides two types of Behaviors:
1. [State Machine](https://github.com/Stateflows/framework/wiki/behaviors/state-machines) (designed to manage **processes**),
2. [Activity](https://github.com/Stateflows/framework/wiki/behaviors/activities) (more suited for **data processing**).

Definition of Behavior (f.e. State Machine structure) is called **Behavior Class**.

For each Behavior Class there can be multiple addressable entities called **Behavior Instances**, distinguished by string-based Instance ID.