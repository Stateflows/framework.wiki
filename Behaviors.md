# Overview

Core concept of Stateflows framework is **Behavior**: piece of **executable logic** which is **addressable**, has its own **persistent state** and can be interacted with by **[Events](https://github.com/Stateflows/framework/wiki/events)** sent to it and received from it.

Behaviors differ in the way they accept and process incoming Events; they can use different _notations_ and have different _structure_, which is also _executed_ differently.

Stateflows provides three Behavior Types:
1. [Action](https://github.com/Stateflows/framework/wiki/actions) (designed for **simple tasks** that do not require structured workflows),
1. [State Machine](https://github.com/Stateflows/framework/wiki/state-machines) (designed to manage **processes**),
2. [Activity](https://github.com/Stateflows/framework/wiki/activities) (more suited for **data processing**).

> Stateflows [State Machine](https://github.com/Stateflows/framework/wiki/state-machines) and [Activity](https://github.com/Stateflows/framework/wiki/activities) notations are based on [UML 2.5.1](https://www.omg.org/spec/UML/2.5.1/PDF) behavioral diagrams specifications.

Definition of Behavior (f.e. State Machine structure) is called **Behavior Class**.

For each Behavior Class there can be multiple addressable Behaviors, distinguished by string-based Instance ID.

# Lifecycle

Each Behavior has its own lifecycle:

1. Before any interaction with it, it has status `NotInitialized`.
> Actually, before any interaction with Behavior, it exist only _virtually_. Behavior represents [virtual actor](https://www.google.com/search?q=virtual+actor+model) in Stateflows framework.

2. By default, first interaction (first [Event](https://github.com/Stateflows/framework/wiki/events) sent to it) initializes Behavior and enables it to consume next incoming Events.
> Initialization can be customized, so developer can decide whether it should happen or not. Refer to [Custom initialization](https://github.com/Stateflows/framework/wiki/custom-initialization) for more details.

3. Behavior can also finish its work and be marked as `Finalized`, which means that no further Events will be consumed by it (with exception of some [System Events](https://github.com/Stateflows/framework/wiki/system-events)).

# Definition

To define Behavior, you must define [State Machine](https://github.com/Stateflows/framework/wiki/state-machines), [Activity](https://github.com/Stateflows/framework/wiki/activities) or [Action](https://github.com/Stateflows/framework/wiki/actions).

## What should I choose?

State Machines are better suited to **manage interactive processes** and Activities are tailored to **process loads of data**. Quick comparison:

| Actions | State Machines | Activities |
| - | - | - |
| Executes chunk of code without additional structures | Models states flow | Models data flow |
| Is executed sequentially | Is executed sequentially | Is executed in parallel |
| Can execute for long time | Should execute quickly | Can execute for long time |
| Doesn't accept [Events](https://github.com/Stateflows/framework/wiki/events) outsite of standard set | Can accept [Events](https://github.com/Stateflows/framework/wiki/events) as [Transition](https://github.com/Stateflows/framework/wiki/transitions) triggers | Can accept [Events](https://github.com/Stateflows/framework/wiki/events) in [AcceptEventActions](https://github.com/Stateflows/framework/wiki/actions) |
| Can accept [Tokens](https://github.com/Stateflows/framework/wiki/tokens) as input |- | Can accept [Tokens](https://github.com/Stateflows/framework/wiki/tokens) as input |
| Can accept [Tokens](https://github.com/Stateflows/framework/wiki/tokens) as input |- | Can produce [Tokens](https://github.com/Stateflows/framework/wiki/tokens) as output |

### When to use State Machine?
* You have a business object which should behave differently in different states,
* You want to integrate actions on a business object that are run by different clients,
* You want to build your UI the way that enables only actions that are available for your business object,
* You want to build UI wizard/creator process.

### When to use Activity?
* You have heavy calculations to run,
* You want to integrate data input from different clients into single processing flow,
* You want to add interactivity to your data processing.

### When to use Action?
* You have a simple, but heavy calculations to run.

### Mixing both worlds
Sometimes there is a need to combine both models, f.e. when process managed by State Machine involves heavy processing steps. Stateflows enables that by allowing developer to extend a State Machine with [Embedded Activities](https://github.com/Stateflows/framework/wiki/embedded-activities) and [Embedded Actions](https://github.com/Stateflows/framework/wiki/embedded-actions).

# Interacting with Behavior

Behavior can be interacted with by sending [Events](https://github.com/Stateflows/framework/wiki/events) to it. In order to do that, Behavior handle must be located using [`IBehaviorLocator`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows.Common/Interfaces/IBehaviorLocator.cs):

```csharp
using Stateflows;

namespace Example
{
    public class DocumentService(IBehaviorLocator locator) // IBehaviorLocator is available via Dependency Injection
    {
        public Task ConfirmAsync(int documentId)
        {
            if (locator.TryLocateBehavior(new BehaviorId(BehaviorType.StateMachine, "Document", documentId.ToString()), out var document))
            {
                await document.SendAsync(new Confirm());
            }
        }
    }
}
```

> Each Behavior Type has its own, specialized types of locator and Behavior handle interfaces:
> * [`IStateMachineLocator`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows.Common/StateMachines/Interfaces/IStateMachineLocator.cs) and [`IStateMachineBehavior`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows.Common/StateMachines/Interfaces/IStateMachineBehavior.cs) for State Machines,
> * [`IActivityLocator`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows.Common/Activities/Interfaces/IActivityLocator.cs) and [`IActivityBehavior`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows.Common/Activities/Interfaces/IActivityBehavior.cs) for Activities,
> * [`IActionLocator`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows.Common/Actions/Interfaces/IActionLocator.cs) and [`IActionBehavior`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows.Common/Actions/Interfaces/IActionBehavior.cs) for Actions.
> 
> For more detailed documentation, please refer to [State Machines](https://github.com/Stateflows/framework/wiki/state-machines#interacting-with-state-machines), [Activities](https://github.com/Stateflows/framework/wiki/activities#interacting-with-activities), and [Actions](https://github.com/Stateflows/framework/wiki/actions#interacting-with-actions), respectively.