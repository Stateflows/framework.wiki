# Overview

Activity is a [Behavior](https://github.com/Stateflows/framework/wiki/behaviors) type that is built on the concept of [UML Activity Diagram](https://www.uml-diagrams.org/activity-diagrams.html).

Activity consists of:

1. Unique name that identifies the Activity Class,
2. Set of [Nodes](https://github.com/Stateflows/framework/wiki/nodes) that represent **steps** or **actions** in the Activity,
3. Set of [Flows](https://github.com/Stateflows/framework/wiki/Flows) that connect Nodes and represent the **flow** of [Tokens](https://github.com/Stateflows/framework/wiki/Tokens) between them.

## Features

Stateflows Activity engine supports the following features:

### Nodes and Flows

[Nodes](https://github.com/Stateflows/framework/wiki/nodes) represent individual steps or actions in the Activity. [Flow](https://github.com/Stateflows/framework/wiki/flows) connect Nodes and define the flow of [Tokens](https://github.com/Stateflows/framework/wiki/tokens) between them. Flows can have Guards to control whether the Token can be passed on and Transformation to convert tokens passing through the flow.

### Initial and Final Nodes

Activities start at an [Initial Node](https://github.com/Stateflows/framework/wiki/initial-node) and end at a [Final Node](https://github.com/Stateflows/framework/wiki/final-node). These special Nodes define the entry and exit points of the Activity.

### Decision and Merge Nodes

[Decision Nodes](https://github.com/Stateflows/framework/wiki/decision-node) allow branching based on conditions, while [Merge Nodes](https://github.com/Stateflows/framework/wiki/merge-node) combine multiple incoming flows into one.

### Fork and Join Nodes

[Fork Nodes](https://github.com/Stateflows/framework/wiki/fork-node) split the flow into multiple parallel paths, while [Join Nodes](https://github.com/Stateflows/framework/wiki/join-node) synchronize parallel flows back into one.

### Exception Handling

Any Exception thrown during the execution of an Activity Node can be catched using [Exception Handler Node](https://github.com/Stateflows/framework/wiki/exception-handler-node) to handle the Exception.

### Observability

Developers can register a class that implements [`IActivityObserver`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/Activities/Interfaces/IActivityObserver.cs) or [`IActivityInterceptor`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/Activities/Interfaces/IActivityInterceptor.cs) to observe or influence the internal flow of the Activity.

### Versioning

Activity definitions can be versioned, ensuring that new versions do not affect already running instances.

# Definition

Let's consider a simple example of an Activity that represents an automated mailing process. It has:
* an initial node,
* three action nodes: 'Get customers', 'Generate offers' and 'Send mails',
* a final node,
* Flows connecting these nodes in sequence.

This is how it looks in UML:
```mermaid
flowchart

initial@{ shape: circle, label: " " }
initial --> get
get(Get customers)
get -->|Customer| generate
generate(Generate offers)
generate -->|Offer| send
send(Send e-mails)
send --> final
final@{ shape: double-circle, label: " "}
```

Equivalent Stateflows notation of the Activity can be defined directly in `Program.cs`:

```csharp
using Stateflows;
using Stateflows.Activities;

var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddStateflows(b => b
        .AddActivity("OfferMailing", b => b
            .AddInitial(b => b
                .AddControlFlow("GetCustomers")
            )
            .AddAction("GetCustomers", b => b
                .AddFlow<Customer>("GenerateOffers")
            )
            .AddAction("GenerateOffers", b => b
                .AddFlow<Offer>("SendMails")
            )
            .AddAction("SendMails", b => b
                .AddControlFlow(FinalNode.Name)
            )
            .AddFinal()
        )
    );
```
Above example Activity directly in `Program.cs` file - it is the simplest way to define it. Yet, for most scenarions it is recommended to define Activities as separate classes:

```csharp
using Stateflows.Activities;

namespace Example
{
    public class OfferMailing : IActivity
    {
        public void Build(IActivityBuilder builder) => builder
            .AddInitial(b => b
                .AddControlFlow("GetCustomers")
            )
            .AddAction("GetCustomers", b => b
                .AddFlow<Customer>("GenerateOffers")
            )
            .AddAction("GenerateOffers", b => b
                .AddFlow<Offer>("SendMails")
            )
            .AddAction("SendMails", b => b
                .AddControlFlow(FinalNode.Name)
            )
            .AddFinal();
    }
}
```

...and then register it in `Program.cs`:

```csharp
using Stateflows;
using Example;

var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddStateflows(b => b
        .AddActivity<OfferMailing>()
    );
```

Type-based definition presented above requires a class that implements the [`IActivity`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows/Activities/Interfaces/Model/IActivity.cs) interface.

## Notation Structure

Stateflows uses the _lambda builder pattern_ to model nested structures. The general idea is to have a lambda with a fluent interface builder per nesting level.

```csharp
    // not actual method names ;-)
    .AddContainer(b => b // 'b' stands for 'builder'
        .AddItem(b => b // next level of structure - next lambda builder
            .AddSubitem()
        )
        .AddItem() // lambda builders are often optional in Stateflows
    )
```

This approach is used to define Flows within Nodes, Nodes within Structured Activities, etc.

# Interacting with Activities

Activity Behavior can be interacted with by sending [Events](https://github.com/Stateflows/framework/wiki/events) to it. To do this, the Behavior handle must be located using [`IActivityLocator`](https://github.com/Stateflows/framework/blob/main/Core/Stateflows.Common/Activities/Interfaces/IActivityLocator.cs):

```csharp
using Stateflows;
using Stateflows.Activities;

namespace Example
{
    public class DocumentService(IActivityLocator locator) // IActivityLocator is available via Dependency Injection
    {
        public Task ApproveAsync(int documentId)
        {
            if (locator.TryLocateActivity(new ActivityId("OfferMailing", Random.Shared.Next()), out var offerMailing))
            {
                await offerMailing.SendAsync(new Initialize());
            }
        }
    }
}
```
