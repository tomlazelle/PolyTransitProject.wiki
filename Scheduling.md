# Scheduling

Deliver an event or command **later**, at a UTC instant. Design and decisions: [ADR 008](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/adr/008-scheduling-abstraction.md). Epic: [#65](https://github.com/tomlazelle/PolyTransitProject/issues/65).

**Status:** the .NET abstraction and a test fake are available (PT-610). Production engines (first-party PostgreSQL scheduler, Hangfire, Quartz) and the Python, TypeScript and Go clients follow in the epic's child stories. Until a provider is registered, `IMessageScheduler` does not resolve; scheduling never falls back to an immediate publish.

Scheduling controls the **first** delivery. It is separate from the consumer retry queues (`<queue>._retry.<ms>`), and ordinary publish/consume services do not run a scheduler.

## Use (.NET)

```csharp
builder.Services.AddMessaging(o => { /* ... */ o.AddPublisher<OrderCancelled>(); o.AddCommandSender<CancelOrderCommand>(); });
builder.Services.AddMessageScheduling<MyProvider>(o => o.Owner = "billing-service");

// event, no earlier than the due time
var r = await scheduler.ScheduleEventAsync(message, DateTimeOffset.UtcNow.AddHours(1),
    new ScheduleOptions { IdempotencyKey = $"payment-window:{orderId}" });

// command to one endpoint
await scheduler.ScheduleCommandAsync("billing", command, dueAtUtc);

var info = await scheduler.GetStatusAsync(r.Id);       // null if unknown
await scheduler.CancelAsync(r.Id);                      // CancelOutcome
await scheduler.RescheduleAsync(r.Id, newDueAtUtc);     // RescheduleResult
```

The message type must be declared like any publish (`AddPublisher` / `AddCommandSender`). It is validated against its registered contract **when you schedule**, and the envelope, headers, message id and trace context are frozen then. A contract change later cannot alter a stored message.

## Rules

| Topic | Behaviour |
|---|---|
| Due time | A UTC instant (offset zero), else `ArgumentException`. Never dispatched early; a past time is dispatched as soon as possible. |
| Status | `Scheduled`, `Dispatching`, `Dispatched` (broker confirmed), `Cancelled`, `Failed`. Status never contains the payload. |
| Cancel / reschedule | Only before dispatch begins. Otherwise `TooLate` and nothing changes; the message may be, or has been, delivered. Cancel is idempotent. A cancelled schedule is not revived. |
| Idempotent create | Same key and content: `AlreadyExists` with the original id. Same key, different content: `ScheduleConflictException`. |
| Delivery | At-least-once. A crash after the broker confirm repeats the same message id; use the inbox to suppress duplicates. Not exactly-once, not millisecond-accurate. |
| Unsupported | A provider that lacks cancel, reschedule, commands or idempotent create throws `SchedulerCapabilityException`. Nothing is approximated. |
| Ownership | `SchedulingOptions.Owner` is stored and checked by providers that report `OwnerChecks`; others' schedules read as not found. |

## Testing

`FakeScheduleProvider` implements the whole state machine in memory with a clock you control: schedule, advance time, call `RunDueAsync(dispatcher)`, assert. It is not durable and has no timer.

Runnable example (no broker or database): `dotnet run --project dotnet/samples/Sample.Scheduling`.

## Writing a provider

Implement `IScheduleProvider`: store the `ScheduleSubmission` durably, hand it to `IScheduledMessageDispatcher` when due (never to the transport), and honour the state machine and race outcomes above.
