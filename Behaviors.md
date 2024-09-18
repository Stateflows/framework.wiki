# Overview

Core concept of Stateflows framework is **Behavior**: piece of **executable logic** which is **addressable**, has its own **persistent state** and can be interacted with by **[Events](https://github.com/Stateflows/framework/wiki/events)** sent to it and received from it.

Stateflows provides two types of Behaviors:
1. [State Machine](https://github.com/Stateflows/framework/wiki/state-machines) (designed to manage **processes**),
2. [Activity](https://github.com/Stateflows/framework/wiki/activities) (more suited for **data processing**).

Definition of Behavior (f.e. State Machine structure) is called **Behavior Class**.

For each Behavior Class there can be multiple addressable entities called **Behavior Instances**, distinguished by string-based Instance ID.

# Lifecycle

Each Behavior Instance has its own lifecycle:

1. Before any interaction with it, it has status `NotInitialized`.
> Actually, before any interaction with Behavior Instance, it exist only _virtually_. Behavior Instance represents [virtual actor](https://www.google.com/search?q=virtual+actor+model) in Stateflows framework.

2. By default, first interaction (first [Event](https://github.com/Stateflows/framework/wiki/events) sent to it) initializes Behavior Instance and enables it to consume next incoming Events.
> Initialization can be customized, so developer can decide whether it should happen or not. Refer to [Custom initialization](https://github.com/Stateflows/framework/wiki/custom-initialization) for more details.

3. Behavior Instance can also finish its work and be marked as `Finalized`, which means that no further Events will be consumed by it (with exception of some [System Events](https://github.com/Stateflows/framework/wiki/system-events)).