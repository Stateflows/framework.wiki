# Time Event Action Node

A Time Event Action Node activates when its typed `TimeEvent` becomes due. It is an event-triggered action: Stateflows schedules the event according to its trigger time, then executes the node and follows its outgoing flows.

## Define a time event

Derive an event from `TimeEvent` and calculate its UTC trigger time from the supplied start instant:

```csharp
public sealed class ReservationExpired : TimeEvent
{
    protected override DateTime GetTriggerTime(DateTime startedAt)
        => startedAt.AddMinutes(15);
}
```

Register the corresponding node with `AddTimeEventAction<TTimeEvent>`:

```csharp
.AddInitial(node => node.AddControlFlow("ReservationTimeout"))
.AddTimeEventAction<ReservationExpired>(
    "ReservationTimeout",
    async c => await reservations.ExpireAsync(
        reservationId, c.CancellationToken),
    node => node.AddControlFlow<FinalNode>())
.AddFinal()
```

The time event is associated with an active Activity node, not a periodic scan of arbitrary nodes. Give the node an outgoing flow when the Activity should continue after the timeout. The runtime hosting the behavior is responsible for delivering scheduled time events; Orleans uses reminders for persisted schedules.

During an Orleans [Activity stream](https://github.com/Stateflows/framework/wiki/activity-streaming#quiescence-timers-and-lifetime), the live session can deliver a due time event before the next checkpoint. Time-event firings remain transactional sources; downstream consumers that mix their output with streamed input become streamed. Future timers do not keep an otherwise idle stream busy. New schedules created during a busy period are volatile until the next checkpoint/quiescence persistence, so crash recovery is limited to the persisted schedule.

See [Accept Event Action Node](https://github.com/Stateflows/framework/wiki/activity-accept-event-action-node), [Final Node](https://github.com/Stateflows/framework/wiki/activity-final-node), and [Orleans Runtime](https://github.com/Stateflows/framework/wiki/orleans-runtime).
