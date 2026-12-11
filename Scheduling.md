# Scheduling

Deliver an event or command **later**, at a UTC instant. Design and decisions: [ADR 008](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/adr/008-scheduling-abstraction.md). Epic: [#65](https://github.com/tomlazelle/PolyTransitProject/issues/65).

**Status:** the .NET abstraction, a test fake (PT-610) and the first-party PostgreSQL scheduler (PT-611) and the Hangfire provider (PT-612) are available. Quartz, the gateway and the Python, TypeScript and Go clients follow in the epic's child stories. Until a provider is registered, `IMessageScheduler` does not resolve; scheduling never falls back to an immediate publish.

Scheduling controls the **first** delivery. It is separate from the consumer retry queues (`<queue>._retry.<ms>`), and ordinary publish/consume services do not run a scheduler.

## Use (.NET)

```csharp
builder.Services.AddMessaging(o => { /* ... */ o.AddPublisher<OrderCancelled>(); o.AddCommandSender<CancelOrderCommand>(); });
builder.Services.AddPostgresScheduling(connectionString, configureScheduling: o => o.Owner = "billing-service", runWorker: false);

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

## Native scheduler (PostgreSQL, PT-611)

Package `PolyTransit.Scheduling.Postgres`, decision record [ADR 009](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/adr/009-native-postgres-scheduler.md), schema [scheduling-postgres.sql](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/scheduling-postgres.sql).

**Two roles, one database.** A service that schedules needs only the connection string. One or more *workers* dispatch due schedules.

```csharp
// scheduling service (API, order service...): stores schedules, no worker
services.AddMessaging(o => { o.UseRabbitMq(); o.AddPublisher<OrderCancelled>(); });
services.AddPostgresScheduling(connectionString, configureScheduling: o => o.Owner = "orders", runWorker: false);

// worker process (declares no message types; creates event routes on first use)
services.AddMessaging(o => o.UseRabbitMq());
services.AddPostgresScheduling(connectionString);                       // runWorker: true by default
```

Publish/consume services deploy neither. Messages are validated and frozen when scheduled, so a worker needs no contracts.

| Option (`NativeSchedulerOptions`) | Default | Meaning |
|---|---|---|
| `PollInterval` | 1 s | Wait after an empty round; also the latency bound after the due time |
| `BatchSize` | 50 | Schedules claimed per round |
| `Lease` | 1 min | How long a claim is held; a dispatch gets at most half |
| `MaxAttempts` | 10 | Claims before a schedule becomes `Failed` (also stops crash loops) |
| `RetryInitialDelay` / `RetryMaxDelay` / `RetryBackoffFactor` | 1 s / 5 min / 2 | Backoff between failed dispatches |
| `Retention` / `PurgeInterval` | 7 d / 1 h | How long `Dispatched` and `Cancelled` rows stay queryable |

**How it behaves**
- Due times are compared with the **database** clock (no clock sync needed); never dispatched early; stored due time rounds up to the microsecond.
- The worker's claim is the cutoff: before it, cancel and reschedule win; after it, `TooLate`. One atomic statement decides.
- Dispatch publishes with a broker confirm, then marks `Dispatched`. If a worker dies in between, another re-dispatches the **same message id** after the lease expires (at-least-once).
- A broker outage fails dispatch attempts; they back off and succeed when the broker returns. Scheduling itself needs only PostgreSQL.
- A command to an endpoint nobody has started keeps failing and retrying until `MaxAttempts`, then `Failed`. `Failed` rows are kept (never auto-purged) with `LastError`.
- Any number of workers; `FOR UPDATE SKIP LOCKED` prevents double dispatch.

**Operating it**
- Status: `GetStatusAsync`, or `SELECT id, state, attempts, last_error, due_at FROM polytransit_schedules`.
- Stuck? `dispatching` with an old `lease_until` is recovered automatically; `failed` needs a look at `last_error` (requeue tooling is not provided yet).
- Run the schema yourself with `createSchema: false` if the app's database user cannot create tables.

**Try it:** `POLYTRANSIT_SCHEDULING_CONNECTION="Host=postgres;Username=polytransit;Password=polytransit;Database=polytransit" docker compose --profile scheduler up -d --build --wait`, then
`curl -XPOST localhost:5051/schedule/order-cancelled -H 'content-type: application/json' -d '{"reason":"expired","delaySeconds":10}'`. `sample-consumer` logs the cancellation 10 seconds later. `GET /schedule/{id}` shows status, `DELETE /schedule/{id}` cancels.

## Hangfire provider (PT-612)

Package `PolyTransit.Scheduling.Hangfire`, decision record [ADR 010](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/adr/010-hangfire-scheduling-provider.md). Your existing Hangfire storage and server do the timing; no PolyTransit scheduler is deployed.

```csharp
// scheduling service: Hangfire storage only (no AddHangfireServer), so it dispatches nothing
services.AddMessaging(o => { o.UseRabbitMq(); o.AddPublisher<OrderCancelled>(); });
services.AddHangfire(c => c.UsePostgreSqlStorage(s => s.UseNpgsqlConnection(connectionString)));
services.AddHangfireScheduling(configureScheduling: o => o.Owner = "orders");

// the process that runs the Hangfire server: same storage, plus messaging (it publishes)
services.AddMessaging(o => o.UseRabbitMq());
services.AddHangfire(c => c.UsePostgreSqlStorage(s => s.UseNpgsqlConnection(connectionString)));
services.AddHangfireServer(o => o.SchedulePollingInterval = TimeSpan.FromSeconds(1));
services.AddHangfireScheduling();
```

The API is the same as above. What differs:

| Topic | Hangfire provider |
|---|---|
| What Hangfire stores | One job per schedule, `HangfireDispatchJob.RunAsync(scheduleId)`. The message is **not** a job argument; it is a PolyTransit record (a Hangfire hash) in the same storage. |
| Storage | Any Hangfire storage with hashes and distributed locks (SQL Server, PostgreSQL, Redis...). The application owns transactions; a schedule is durable when `Schedule...` returns. |
| Timing | Bounded by Hangfire's `SchedulePollingInterval` (default 15 s) plus up to 1 s: Hangfire truncates its schedule index to whole seconds, so PolyTransit rounds the time **up** and never dispatches early. |
| Cancel / reschedule | Atomic Hangfire state change while the job is `Scheduled`/`Enqueued`; once a worker has it (`Processing`, `Succeeded`, `Failed`) the answer is `TooLate`. A retry waiting for its next attempt can still be cancelled. |
| Retries | Hangfire's automatic retry: 10 attempts, delays 1 s to 1 h, then the job is `Failed` (kept, with its error in `GetStatusAsync`). |
| Duplicates | At-least-once, same message id. Storages with serializable transactions (Hangfire.PostgreSql) abort writes under concurrency; PolyTransit treats the post-publish bookkeeping as best effort so that does not republish. |
| Operations | The Hangfire dashboard shows the jobs; PolyTransit schedule ids are the job argument. |

**Try it:** `POLYTRANSIT_SCHEDULING_PROVIDER=hangfire POLYTRANSIT_SCHEDULING_CONNECTION="Host=postgres;Username=polytransit;Password=polytransit;Database=polytransit" docker compose --profile hangfire up -d --build --wait`, then the same `curl` calls as for the native scheduler. Use one provider at a time.
