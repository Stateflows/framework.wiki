# Activities

An Activity is a Stateflows behavior modeled as a UML Activity: a graph of nodes connected by control and object flows. Actions perform work, control nodes route or synchronize execution, and typed tokens carry data. Activities can also react to events while event-accepting nodes are active.

```mermaid
flowchart LR
    start((●)) --> read(Read order)
    read -->|Order| valid{Has order lines?}
    valid -->|nonempty| ship(Reserve stock)
    valid -->|else| reject(Reject order)
    ship --> done(((◎)))
    reject --> done
```

Mermaid approximation: the diagram emphasizes Activity routing, not full UML notation. Rounded boxes represent actions, the diamond represents a decision, and the initial/final circles are visual approximations. Dedicated pages identify limitations for bars, boundary nodes, and nested execution. [Mermaid diagram inventory](https://github.com/Stateflows/framework/wiki/mermaid-diagrams) lists every diagram and its notation limitations.

The normative notation and node/edge semantics are in [OMG UML 2.5.1, §15 Activities](https://www.omg.org/spec/UML/2.5.1/PDF). Stateflows-specific behavior is implemented in the [Activities core](https://github.com/Stateflows/framework/tree/main/Core/Stateflows/Activities) and covered by the [Activity integration tests](https://github.com/Stateflows/framework/tree/main/Tests/Activity.IntegrationTests).

## Define and register an Activity

The lambda builder style defines nodes by names and callbacks. `AddAction` takes the node name, its asynchronous action, and an optional builder for outgoing flows. Object flows declare the token type they carry; control flows carry no application data.

```csharp
using Stateflows;
using Stateflows.Activities;

builder.Services.AddStateflows(stateflows => stateflows
    .AddActivities(activities => activities
    .AddActivity("OrderFulfilment", activity => activity
        .AddInitial(node => node.AddControlFlow("LoadOrder"))
        .AddAction(
            "LoadOrder",
            async c => c.Output(await orders.LoadAsync(
                orderId, c.CancellationToken)),
            node => node.AddFlow<Order>("CheckStock"))
        .AddDecision<Order>("CheckStock", decision => decision
            .AddFlow("ReserveStock", flow => flow
                .AddGuard(async c => c.Token.Lines.Count > 0))
            .AddElseFlow("RejectOrder"))
        .AddAction(
            "ReserveStock",
            async c => await stock.ReserveAsync(
                c.GetTokensOfType<Order>().Single(), c.CancellationToken),
            node => node.AddControlFlow<FinalNode>())
        .AddAction("RejectOrder", async c =>
            await orders.RejectAsync(orderId, c.CancellationToken),
            node => node.AddControlFlow<FinalNode>())
        .AddFinal())));
```

For larger definitions, implement `IActivity` and define the graph in its static `Build(IActivityBuilder)` method, then register the type with `AddActivity<TActivity>()`. See [Behaviors](https://github.com/Stateflows/framework/wiki/behaviors) for behavior registration, identity, and event handling.

Typed runtime elements can inject application services, `IActivityContext`, and common behavior/execution contexts. Node activation supplies `INodeContext`; flow guard/transformation activation supplies `IFlowContext` instead. Graph exception-handler nodes additionally receive `IExceptionContext`. Input/output token interfaces are injectable into workers as well. These execution services are not available to the static graph-building method. See [Dependency Injection](https://github.com/Stateflows/framework/wiki/dependency-injection#activity-contexts-and-tokens) for the availability table and examples.

## How execution works

Declare supported boundary types with `AddInputPin<TToken>` and `AddOutputPin<TToken>`.
Input pin flows use `pin.AddFlow(target)` without repeating the token type; producers
target `OutputPin<TToken>`. Each type has a distinct pin at the root or inside a
structured, iterative, or parallel scope. Pin-only inputs reject the entire unsupported
token batch before initialization or streaming admission. `ICurrentNodeContext`
exposes scoped `InputPins` and `OutputPins` metadata. The deprecated `AddInput`,
`AddOutput`, and `OutputNode` paths remain permissive for migration.
See [Input Pins](https://github.com/Stateflows/framework/wiki/activity-input-node)
and [Output Pins](https://github.com/Stateflows/framework/wiki/activity-output-node).

Initialization executes Initial nodes and follows enabled flows. Nodes activate according to their incoming flows, node options, and event triggers. Action nodes receive routed tokens, execute, and may output new tokens. A Final Node terminates the current Activity execution. Activities that should remain reactive can instead leave event-accepting nodes active.

Ordinary event delivery is run-to-completion: the caller waits while the event's enabled data-flow work executes until there is nothing more to process. Waiting for a future event or missing token is not executing work, so an initialized Activity can remain reactive between calls.

### Streaming on Orleans

An Activity can also process a live stream while accepting further token batches and regular steering events. Send input with `StreamInputAsync` to start or join this mode; no graph-wide opt-in is required:

```csharp
var admission = await activity.StreamInputAsync(input => input.Add(workItem));
if (admission.Status != EventStatus.Accepted)
    throw new InvalidOperationException($"Admission failed: {admission.Status}.");

// Persist a firing-boundary snapshot without sending application input.
var checkpoint = await activity.CheckpointAsync();
if (checkpoint.Status != EventStatus.Consumed)
    throw new InvalidOperationException($"Checkpoint failed: {checkpoint.Status}.");
```

This is an **Orleans-only Stateflows extension**, not a change to the default execution mode or an additional UML node type. Both modes share one behavior instance and network. Regular transactions remain ordered and nonoverlapping, but a regular call can hand mixed-token descendants to streaming rather than waiting for them. Values are shared live state without rollback during the streaming busy period; values and marking are saved at natural quiescence or an explicit checkpoint. `Accepted` is volatile admission, not completion or durability.

Read [Activity Streaming](https://github.com/Stateflows/framework/wiki/activity-streaming) before relying on its concurrency, publication, cancellation, and failure guarantees. [Activity Checkpoints](https://github.com/Stateflows/framework/wiki/activity-checkpoints) explains barriers and restart behavior.

Control flow carries execution only. Object flow carries typed values. An object-flow guard can filter each token and a transformation can convert it while traversing that edge. See [Flows](https://github.com/Stateflows/framework/wiki/activity-flows), [Control Flow](https://github.com/Stateflows/framework/wiki/activity-control-flow), [Data Flow](https://github.com/Stateflows/framework/wiki/activity-data-flow), and [Tokens](https://github.com/Stateflows/framework/wiki/activity-tokens).

## Building blocks

| Purpose | Node or concept |
|---|---|
| Entry, completion, and nested boundaries | [Initial](https://github.com/Stateflows/framework/wiki/activity-initial-node), [Final](https://github.com/Stateflows/framework/wiki/activity-final-node), [Input](https://github.com/Stateflows/framework/wiki/activity-input-node), [Output](https://github.com/Stateflows/framework/wiki/activity-output-node) |
| Work and routing | [Action](https://github.com/Stateflows/framework/wiki/activity-action-node), [Decision](https://github.com/Stateflows/framework/wiki/activity-decision-node), [Merge](https://github.com/Stateflows/framework/wiki/activity-merge-node) |
| Branching and synchronization | [Fork](https://github.com/Stateflows/framework/wiki/activity-fork-node), [Join](https://github.com/Stateflows/framework/wiki/activity-join-node), [Implicit fork and join](https://github.com/Stateflows/framework/wiki/activity-implicit-fork-and-join) |
| Nested execution | [Structured](https://github.com/Stateflows/framework/wiki/activity-structured-activity-node), [Iterative](https://github.com/Stateflows/framework/wiki/activity-iterative-activity-node), [Parallel](https://github.com/Stateflows/framework/wiki/activity-parallel-activity-node) Activity Nodes |
| Retained data and events | [Data Store](https://github.com/Stateflows/framework/wiki/activity-data-store-node), [Accept Event](https://github.com/Stateflows/framework/wiki/activity-accept-event-action-node), [Send Event](https://github.com/Stateflows/framework/wiki/activity-send-event-action-node), [Publish Event](https://github.com/Stateflows/framework/wiki/activity-publish-event-action-node), and [Time Event](https://github.com/Stateflows/framework/wiki/activity-time-event-action-node) action nodes |

For node naming, typed node definitions, and the general UML-to-builder correspondence, see [Nodes](https://github.com/Stateflows/framework/wiki/activity-nodes).

Activities also support built-in, scope-aware graph exception handling through node-level handlers. See [Activity Exception Handling](https://github.com/Stateflows/framework/wiki/activity-exception-handling).

## Interacting with Activities

Locate an Activity by its name and string instance ID with `IActivityLocator`, then send it an event through the behavior handle:

```csharp
using System;
using System.Threading.Tasks;
using Stateflows;
using Stateflows.Activities;

public sealed record StartOrder;

public sealed class OrderService(IActivityLocator locator)
{
    public async Task StartAsync(string orderId)
    {
        if (!locator.TryLocateActivity(
                new ActivityId("OrderFulfilment", orderId),
                out var activity))
        {
            throw new InvalidOperationException(
                $"Activity for order '{orderId}' could not be located.");
        }

        await activity.SendAsync(new StartOrder());
    }
}
```

The located handle implements `IActivityBehavior`, which extends `IBehavior` and `IInputOutput`. Its additions cover Activity status, token input, collected output, and output notifications:

| Method | Result | Purpose |
|---|---|---|
| `GetStatusAsync(headers)` | `Task<RequestResult<ActivityInfo>>` | Query lifecycle status, expected events, and active nodes. Headers are optional. |
| `WatchStatusAsync(Action<ActivityInfo>)` | `Task<IWatcher>` | Watch published Activity status notifications. |
| `SendInputAsync(tokensAction, headers)` | `Task<RequestResult<TokensOutput>>` | Build an input batch containing one or more token types, with optional headers. |
| `SendInputAsync<TToken>(params TToken[] tokens)` | `Task<RequestResult<TokensOutput>>` | Submit a batch of one token type. |
| `StreamInputAsync(tokensAction, headers)` | `Task<SendResult>` | Orleans-only nonblocking token admission. `Accepted` does not mean completed or durable. |
| `CheckpointAsync(headers)` | `Task<SendResult>` | Orleans-only standalone checkpoint; `Consumed` means the snapshot committed. Does not implicitly initialize the Activity. |
| `GetOutputAsync()` | `Task<RequestResult<TokensOutput>>` | Query the Activity's accumulated output tokens. |
| `GetOutputAsync<TToken>()` | `Task<RequestResult<TokensOutput<TToken>>>` | Query accumulated output assignable to a token type. |
| `WatchOutputAsync(Action<ITokensOutput>)` | `Task<IWatcher>` | Watch newly published output batches of all token types. |
| `WatchOutputAsync<TToken>(Action<IEnumerable<TToken>>)` | `Task<IWatcher>` | Watch newly published output batches for one token type. |

### Query and watch active nodes

`ActivityInfo` extends `BehaviorInfo` with a typed `ActivityId` and `ActiveNodes`, an `IReadOnlyTree<string>` describing the active node configuration. The inherited `BehaviorStatus` and `ExpectedEvents` describe lifecycle status and expected event names.

The following examples assume an `IActivityBehavior activity` has been located:

```csharp
using Stateflows.Common;

var result = await activity.GetStatusAsync();
if (result.Status != EventStatus.Consumed || result.Response is null)
{
    throw new InvalidOperationException(
        $"Could not query the Activity: {result.Status}.");
}

foreach (var node in result.Response.ActiveNodes.GetAllNodes())
{
    Console.WriteLine(node.Value);
}

await using var statusWatcher = await activity.WatchStatusAsync(
    (ActivityInfo info) => Console.WriteLine(info.BehaviorStatus));
```

Keep the handle typed as `IActivityBehavior` to obtain `ActivityInfo`; `IBehavior.GetStatusAsync` requests general `BehaviorInfo`. The explicitly typed watch callback selects the Activity-specific overload. Status notifications are snapshots published when the engine reports a state change, not a trace of each node invocation.

### Send input tokens

Token input enters through the Activity's Input Node. The graph must route the supplied token types to consumers; sending tokens does not bypass flows or inject them into arbitrary action nodes. See [Input Node](https://github.com/Stateflows/framework/wiki/activity-input-node) and [Tokens](https://github.com/Stateflows/framework/wiki/activity-tokens).

For a graph that accepts `decimal` tokens and exports a calculated `decimal`:

```csharp
var result = await activity.SendInputAsync<decimal>(10m, 25m);
if (result.Status != EventStatus.Consumed || result.Response is null)
{
    throw new InvalidOperationException(
        $"The Activity did not return token output: {result.Status}.");
}

foreach (var total in result.Response.GetOfType<decimal>())
{
    Console.WriteLine(total);
}
```

For a mixed-type batch, use the builder overload:

```csharp
var result = await activity.SendInputAsync(input => input
    .Add("order-42")
    .AddRange(10m, 25m));
```

`ITokensInput.Add<TToken>` adds one token; `AddRange<TToken>` adds several. The builder overload also accepts an optional header dictionary. The generic `params` overload has no headers parameter.

Input may initialize an Activity or activate its Input Node in an already-running graph. Do not treat `SendInputAsync` as waiting for eventual completion of an interactive Activity: output can be empty, or a request may produce no token response during initialization. Check both `Status` and `Response`; use output watches or later output queries for results produced by subsequent events.

While an Orleans stream is active, regular token requests (`SendInputAsync`/`RequestAsync` with token input) are rejected. Use `StreamInputAsync` for admission, or `SendAsync(new TokensInput().Add(...))` for a regular transactional send; consume results through watches or output queries. A regular send can return after its work is handed off to streamed descendants, so its return is not an eventual-output guarantee.

### Query collected output

Only tokens exported by the Activity graph are output; arbitrary intermediate node tokens are not exposed by these methods.

```csharp
var result = await activity.GetOutputAsync<decimal>();
if (result.Status != EventStatus.Consumed || result.Response is null)
{
    throw new InvalidOperationException(
        $"Could not query Activity output: {result.Status}.");
}

foreach (var total in result.Response.GetAll())
{
    Console.WriteLine(total);
}
```

The untyped overload returns `TokensOutput`, read with `GetOfType<TToken>()`; the typed overload returns `TokensOutput<TToken>`, read with `GetAll()`. Type filtering includes assignable derived types. These requests read accumulated output without clearing it and do not wait for future output or Activity completion.

### Watch new output

```csharp
await using var outputWatcher = await activity.WatchOutputAsync<decimal>(
    totals =>
    {
        foreach (var total in totals)
        {
            Console.WriteLine(total);
        }
    });
```

The untyped watch callback receives `ITokensOutput`; use its `GetAllOfType<TToken>()` method. Unlike the concrete `TokensOutput` response, that interface does not expose `GetOfType<TToken>()`.

Activities automatically publish nonempty batches as output is produced, including typed notifications for applicable base types and interfaces. Watches receive these output batches, not the entire accumulated history returned by `GetOutputAsync`. Register the watcher before the input or event that may produce output.

Status and output watches return `IWatcher`. They are volatile client watches, not durable behavior-to-behavior subscriptions; keep the handle and watcher alive, then dispose the watcher when finished.

### Common Behavior operations

The handle also supports `SendAsync`, `RequestAsync`, general notification watches, `ResetAsync`, and `FinalizeAsync`. Event-accepting nodes determine which application events can drive the running graph. See [Messaging Patterns](https://github.com/Stateflows/framework/wiki/messaging-patterns) for shared delivery and subscription semantics, and [Observability](https://github.com/Stateflows/framework/wiki/observability) for internal execution hooks.
