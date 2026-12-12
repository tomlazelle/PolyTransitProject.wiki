# Scheduling

Deliver an event or command **later**, at a UTC instant. Design and decisions: [ADR 008](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/adr/008-scheduling-abstraction.md). Epic: [#65](https://github.com/tomlazelle/PolyTransitProject/issues/65).

**Status:** the .NET abstraction, a test fake (PT-610) and the first-party PostgreSQL scheduler (PT-611) the Hangfire provider (PT-612) the Quartz.NET provider (PT-613) and the HTTP gateway (PT-614) are available, and the Python abstraction and test fake (PT-620) the Python gateway client for the native scheduler (PT-621), Hangfire (PT-622) and Quartz (PT-623), the TypeScript abstraction, test fake and gateway clients (PT-630..633), and the Go abstraction and test fake (PT-640). The Go native scheduler (PT-641), Hangfire (PT-642) and Quartz (PT-643) clients are available, which completes the epic's SDK work in the epic's child stories. Until a provider is registered, `IMessageScheduler` does not resolve; scheduling never falls back to an immediate publish.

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

## Use (Python, PT-620)

```python
from datetime import datetime, timedelta, timezone
from polytransit import Scheduler, create_provider

scheduler = Scheduler(create_provider("fake"), registry_url="http://registry:5050")   # a real provider arrives with PT-621..623
scheduler.events("orders.order-cancelled:1.0")
scheduler.commands("billing.charge-card:1.0")

async with scheduler:                                    # loads and compiles the contracts, closes the provider on exit
    r = await scheduler.schedule_event("orders.order-cancelled", {"orderId": "o-1"},
                                       due_at_utc=datetime.now(timezone.utc) + timedelta(hours=1), idempotency_key="cancel:o-1")
    await scheduler.schedule_command("billing.charge-card", "billing", {"orderId": "o-1"}, due_at_utc=due)
    info = await scheduler.get_status(r.id)              # ScheduleInfo or None; never contains the payload
    await scheduler.cancel(r.id)                         # CancelOutcome: cancelled / alreadyCancelled / tooLate / notFound
    await scheduler.reschedule(r.id, new_due)            # RescheduleResult: rescheduled / tooLate / cancelled / notFound
```

Same rules as .NET: naive or non-UTC `datetime` is a `ValueError` (never silently converted), the payload is validated against its contract before the provider is called (`ContractValidationError`), the same idempotency key with different content raises `ScheduleConflictError`, an operation the provider does not support raises `SchedulerCapabilityError`, and a backend outage raises `SchedulerUnavailableError` (nothing was changed). `close()` refuses new calls and waits for in-flight ones. Enum values and `ScheduleId` (`sch_` + 32 hex, pattern `[A-Za-z0-9._:-]{1,128}`) are the gateway's wire values, checked against the OpenAPI file in tests.

`FakeScheduleProvider` is the test double: `begin_dispatch`, `complete_dispatch` and `fail_dispatch` play the backend's worker so you can test the `tooLate` races. Providers implement `ScheduleProvider` (`create`, `get`, `cancel`, `reschedule`, `close`, `capabilities`) and register with `register_provider(name, factory)`. Runnable: `python python/examples/scheduling_fake.py`.

### Python: native PostgreSQL scheduler (PT-621)

The Python SDK reaches a real backend through the gateway, so the first-party scheduler needs no Python-side database driver or worker:

```python
from polytransit import Scheduler, create_provider

provider = create_provider("native", base_url="https://scheduling.internal", token=my_token)   # "gateway" is the same class; token may be a callable
scheduler = Scheduler(provider, registry_url="http://registry:5050")     # validates locally; the gateway validates again
scheduler.events("orders.order-cancelled:1.0")                          # events("...", validate=False) = only the gateway validates, no registry needed
async with scheduler:                                                   # start() reads GET /v1/capabilities and refuses an API version other than 1
    ...
```

Run the gateway with `Gateway:Backend=postgres` (and its dispatcher, `Gateway:Dispatch=true` or a separate worker). Gateway answers map to the same types as the fake: `202/200` to `Created/AlreadyExists`, `409 idempotency_conflict` to `ScheduleConflictError`, `422 contract_invalid` to `ContractValidationError`, `409 too_late` to `TooLate`, `404` to `NotFound`/`None`, `401/403` to `SchedulerAuthError`, `501` to `SchedulerCapabilityError`, `400/413/422 contract_not_served` to `ScheduleRejectedError`, and an unreachable gateway or `5xx` to `SchedulerUnavailableError` (nothing was changed). A failed create is safe to retry only with an `idempotency_key`. Bearer tokens are never put in an error message.

Tested against a real gateway (`tests/test_scheduling_live.py`): idempotency, status, reschedule, cancel, delivery through RabbitMQ with the scheduled message id, a gateway restart before the due time, and a broker outage across the due time (delivered after the broker returns). Runnable: `python/examples/scheduling_gateway.py`.

### Python: Hangfire (PT-622)

No Hangfire or .NET runtime in the Python service: run the gateway with `Gateway:Backend=hangfire` next to your existing Hangfire server and storage (the gateway writes the PolyTransit record and the stable job; your Hangfire server dispatches it), then:

```python
scheduler = Scheduler(create_provider("hangfire", base_url="https://scheduling.internal", token=my_token), registry_url="http://registry:5050")
```

`"hangfire"`, `"native"` and `"gateway"` are the same client; the name only documents which backend you expect, and `scheduler.capabilities.provider` reports what the gateway actually runs. Everything else is as for the native scheduler, with the Hangfire provider's rules (ADR 010): a due time is rounded up to the next second, cancel and reschedule use Hangfire's atomic state change (`tooLate` when the server already took the job). Idempotency keys make client retries safe: after a timeout (`SchedulerUnavailableError.maybe_applied`) repeat the create with the same key and you get `alreadyExists` with the original id and message id. The owner (JWT `tenant`, else `sub`) is the gateway's, so a retry from another identity cannot see or change the schedule.

Tested live (`POLYTRANSIT_GATEWAY_BACKEND=hangfire`, `POLYTRANSIT_SCHEDULING_PROVIDER=hangfire pytest tests/test_scheduling_live.py`): Python client, gateway, Hangfire on PostgreSQL, RabbitMQ and a consumer, including a lost-response retry, a gateway restart and a broker outage.

### Python: Quartz (PT-623)

No Quartz.NET in the Python service: run the gateway with `Gateway:Backend=quartz` against your Quartz job store (and your Quartz scheduler nodes, or `Gateway:Dispatch=true` for a small setup), then:

```python
scheduler = Scheduler(create_provider("quartz", base_url="https://scheduling.internal", token=my_token), registry_url="http://registry:5050")
```

Same client, same portable `ScheduleId`, idempotency keys, errors and canonical envelope as the other backends. Quartz specifics a caller can observe (ADR 011): a due time already in the past, or one missed while no scheduler node ran (a misfire), is never dropped: it is dispatched as soon as a node is back, and `get_status` then shows `dispatched` with `dispatched_at_utc` later than `due_at_utc`, which is how you see lateness. A failed dispatch retries with backoff (`attempts`, `status` stays `scheduled`) and ends `failed`; a waiting retry can still be cancelled. Quartz idles up to 30 s between checks unless the node sets `IdleWaitTime`, so allow for that in timing expectations.

**Availability, authorization and configuration are the gateway's, separate from the messaging transport:** the Python service configures `base_url` and a token for the gateway, and `amqp_url`/`registry_url` only for its own publishing and consuming. If the gateway is down only scheduling calls fail (`SchedulerUnavailableError`); publishing and consuming carry on. Scheduling never replaces consumer retry.

Tested live (`POLYTRANSIT_GATEWAY_BACKEND=quartz`, `POLYTRANSIT_SCHEDULING_PROVIDER=quartz pytest tests/test_scheduling_live.py`): Python client, gateway, Quartz on PostgreSQL, RabbitMQ and a consumer, including a late schedule, a lost-response retry, a gateway restart and a broker outage.

## Use (TypeScript, PT-630)

```ts
import { Scheduler, createProvider } from "polytransit";

const scheduler = new Scheduler({ provider: createProvider("fake"), registryUrl: "http://registry:5050" }); // a real provider arrives with PT-631..633
scheduler.events("orders.order-cancelled:1.0");
scheduler.commands("billing.charge-card:1.0");
await scheduler.start();                                   // loads and compiles the contracts, opens the provider

const r = await scheduler.scheduleEvent("orders.order-cancelled", { orderId }, new Date(Date.now() + 3_600_000), { idempotencyKey: "cancel:o-1" });
await scheduler.scheduleCommand("billing.charge-card", "billing", { orderId }, due, { signal });
const info = await scheduler.getStatus(r.id);              // ScheduleInfo | undefined; never contains the payload
await scheduler.cancel(r.id);                              // "cancelled" | "alreadyCancelled" | "tooLate" | "notFound"
await scheduler.reschedule(r.id, newDue);                  // { outcome: "rescheduled" | "tooLate" | "cancelled" | "notFound", dueAtUtc? }
await scheduler.close();                                   // refuses new calls, waits for in-flight ones, closes the provider (also `await using`)
```

Same rules as .NET and Python. The due time is a `Date` (an absolute instant); strings, numbers and invalid dates are a `TypeError`. The payload is validated against its contract before the provider is called (`ContractValidationError`), and `NaN`/`Infinity`/`bigint` are refused rather than silently becoming `null`. The same key with different content throws `ScheduleConflictError`; an unsupported operation throws `SchedulerCapabilityError`; a backend outage throws `SchedulerUnavailableError` (`maybeApplied` says whether the request may have taken effect). Every call takes an `AbortSignal`: aborting before the request is sent changes nothing, aborting a write already sent leaves the outcome unknown. `ScheduleId` is a branded string (`sch_` + 32 hex, `[A-Za-z0-9._:-]{1,128}`); the string unions are the gateway's wire values, checked against the OpenAPI file in tests.

`FakeScheduleProvider` is the test double (`beginDispatch`, `completeDispatch`, `failDispatch` play the backend's worker to test the `tooLate` races). Providers implement `ScheduleProvider` and register with `registerProvider(name, factory)`. Runnable: `npm run build && node typescript/examples/scheduling-fake.mjs`.

### TypeScript: native PostgreSQL scheduler (PT-631)

The TypeScript SDK reaches a real backend through the gateway, so the first-party scheduler needs no Node-side database driver or worker:

```ts
import { Scheduler, createProvider } from "polytransit";

const provider = createProvider("native", { baseUrl: "https://scheduling.internal", token: myToken }); // "gateway" is the same class; token may be a function (rotation)
const scheduler = new Scheduler({ provider, registryUrl: "http://registry:5050" });   // validates locally; the gateway validates again
scheduler.events("orders.order-cancelled:1.0");                                         // events("...", { validate: false }): only the gateway validates, no registry needed
await scheduler.start();                                                                // reads GET /v1/capabilities, refuses an API version other than 1
```

Run the gateway with `Gateway:Backend=postgres` (and its dispatcher, `Gateway:Dispatch=true` or a separate worker). Gateway answers map to the same types as the fake and as Python: `202/200` to `created/alreadyExists`, `409 idempotency_conflict` to `ScheduleConflictError`, `422 contract_invalid` to `ContractValidationError`, `409 too_late` to `tooLate`, `404 not_found` to `notFound`/`undefined`, `401/403` to `SchedulerAuthError`, `501` to `SchedulerCapabilityError`, `400/413/422 contract_not_served` to `ScheduleRejectedError`, and an unreachable, slow or failing gateway to `SchedulerUnavailableError`. Its `maybeApplied` is false only when the request provably never took effect (connection refused, or the gateway said it failed first); after a timeout or lost response to a write it is true, and a create is then safe to repeat only with an `idempotencyKey`. A 404 without the gateway's own `not_found` body (a wrong `baseUrl`, a proxy) is an error, never "unknown schedule". `timeoutMs` (default 10 s) bounds each request; the caller's `AbortSignal` surfaces as an `AbortError`. Tokens are never put in an error message.

Tested against a real gateway (`test/scheduling-live.test.ts`): idempotency, status, reschedule, cancel, delivery through RabbitMQ with the scheduled message id, a late schedule, a lost-response retry, a gateway restart before the due time, and a broker outage across the due time (delivered after the broker returns). Runnable: `typescript/examples/scheduling-gateway.mjs`.

### TypeScript: Hangfire (PT-632)

No Hangfire or .NET runtime in the Node service: run the gateway with `Gateway:Backend=hangfire` next to your existing Hangfire server and storage, then:

```ts
const scheduler = new Scheduler({ provider: createProvider("hangfire", { baseUrl: "https://scheduling.internal", token: myToken }), registryUrl: "http://registry:5050" });
```

`"hangfire"`, `"native"` and `"gateway"` are the same client; the name documents which backend you expect and `scheduler.capabilities.provider` reports what the gateway actually runs. Hangfire's rules apply (ADR 010): a due time is rounded up to the next second, cancel and reschedule use Hangfire's atomic state change (`tooLate` when the server already took the job). After a timeout (`SchedulerUnavailableError.maybeApplied`) repeat the create with the same `idempotencyKey` and you get `alreadyExists` with the original id and message id. The owner (JWT `tenant`, else `sub`) is the gateway's, so another identity cannot see or change the schedule.

Tested live (`POLYTRANSIT_GATEWAY_BACKEND=hangfire`, `POLYTRANSIT_SCHEDULING_PROVIDER=hangfire`, `test/scheduling-live.test.ts`): TypeScript client, gateway, Hangfire on PostgreSQL, RabbitMQ and a consumer, including a lost-response retry, a gateway restart and a broker outage.

### TypeScript: Quartz (PT-633)

No Quartz.NET in the Node service: run the gateway with `Gateway:Backend=quartz` against your Quartz job store (and your Quartz scheduler nodes, or `Gateway:Dispatch=true` for a small setup), then:

```ts
const scheduler = new Scheduler({ provider: createProvider("quartz", { baseUrl: "https://scheduling.internal", token: myToken }), registryUrl: "http://registry:5050" });
```

Same client, `ScheduleId`, idempotency keys, errors and canonical envelope as the other backends. Quartz specifics a caller can observe (ADR 011): a due time already in the past, or one missed while no scheduler node ran (a misfire), is never dropped: it is dispatched as soon as a node is back, and `getStatus` then shows `dispatched` with `dispatchedAtUtc` later than `dueAtUtc`. A failed dispatch retries with backoff (`attempts` rises, `status` stays `scheduled`) and ends `failed`; a waiting retry can still be cancelled. Quartz idles up to 30 s between checks unless the node sets `IdleWaitTime`.

**Availability, authorization and configuration are the gateway's, separate from the messaging transport:** the Node service configures `baseUrl` and a token for the gateway, and `amqpUrl`/`registryUrl` only for its own publishing and consuming. If the gateway is down only scheduling calls fail (`SchedulerUnavailableError`); publishing and consuming carry on. Scheduling never replaces consumer retry.

Tested live (`POLYTRANSIT_GATEWAY_BACKEND=quartz`, `POLYTRANSIT_SCHEDULING_PROVIDER=quartz`, `test/scheduling-live.test.ts`): TypeScript client, gateway, Quartz on PostgreSQL, RabbitMQ and a consumer, including a late schedule, a lost-response retry, a gateway restart and a broker outage.

## Use (Go, PT-640)

```go
s, _ := polytransit.NewScheduler(polytransit.SchedulerConfig{Provider: provider, RegistryURL: "http://registry:5050"}) // provider: a real one arrives with PT-641..643
_ = s.Events("orders.order-cancelled:1.0")
_ = s.Commands("billing.charge-card:1.0")
_ = s.Start(ctx)                                    // loads and compiles the contracts, opens the provider
defer s.Close(ctx)                                  // refuses new calls, waits for in-flight ones (or ctx), closes the provider

r, err := s.ScheduleEvent(ctx, "orders.order-cancelled", payload, time.Now().Add(time.Hour), polytransit.WithIdempotencyKey("cancel:o-1"))
_, err = s.ScheduleCommand(ctx, "billing.charge-card", "billing", payload, due)
info, err := s.GetStatus(ctx, string(r.ID))         // (*ScheduleInfo, error); (nil, nil) when unknown; never contains the payload
outcome, err := s.Cancel(ctx, string(r.ID))         // CancelCancelled | CancelAlreadyCancelled | CancelTooLate | CancelNotFound
res, err := s.Reschedule(ctx, string(r.ID), newDue) // res.Outcome: RescheduleRescheduled | RescheduleTooLate | RescheduleCancelled | RescheduleNotFound
```

Same rules as the other SDKs. A `time.Time` is an absolute instant (converted to UTC, rounded up to the millisecond so it is never early); the zero time is refused. The payload is validated against its contract before the provider is called (`*ContractValidationError`); `NaN` and unserializable values are refused. The same key with different content returns `*ScheduleConflictError`; an unsupported operation returns `*SchedulerCapabilityError`; a backend outage returns `*SchedulerUnavailableError` (`MaybeApplied` says whether the request may have taken effect). Every failure matches `errors.Is(err, polytransit.ErrScheduling)`; `ErrSchedulerNotStarted`, `ErrSchedulerClosed` and `ErrSchedulerAuth` are the lifecycle and credential sentinels. Every call takes a `context.Context`: cancelling before the request is sent changes nothing, cancelling a write already sent leaves the outcome unknown. `ScheduleID` is a string type (`sch_` + 32 hex, `[A-Za-z0-9._:-]{1,128}`); the status and outcome constants are the gateway's wire values, checked against the OpenAPI file in tests.

`FakeScheduleProvider` is the test double (`BeginDispatch`, `CompleteDispatch`, `FailDispatch` play the backend's worker to test the `tooLate` races). Providers implement `ScheduleProvider` (and optionally `ProviderOpener`) and register with `RegisterProvider(name, factory)`. Runnable: `cd go && go run ./examples/scheduling_fake`.

### Go: native PostgreSQL scheduler (PT-641)

The Go SDK reaches a real backend through the gateway, so the first-party scheduler needs no Go-side database driver or worker:

```go
provider, _ := polytransit.CreateProvider("native", map[string]any{"baseUrl": "https://scheduling.internal", "token": myToken})
// or: polytransit.NewGatewayScheduleProvider(polytransit.GatewayConfig{BaseURL: ..., TokenFunc: rotating, Timeout: 5 * time.Second})
s, _ := polytransit.NewScheduler(polytransit.SchedulerConfig{Provider: provider, RegistryURL: "http://registry:5050"}) // validates locally; the gateway validates again
_ = s.Events("orders.order-cancelled:1.0") // s.Events("...", polytransit.Unvalidated()): only the gateway validates, no registry needed
_ = s.Start(ctx)                           // reads GET /v1/capabilities, refuses an API version other than 1
```

Run the gateway with `Gateway:Backend=postgres` (and its dispatcher, `Gateway:Dispatch=true` or a separate worker). Gateway answers map to the same types as the other SDKs: `202/200` to `CreateCreated/CreateAlreadyExists`, `409 idempotency_conflict` to `*ScheduleConflictError`, `422 contract_invalid` to `*ContractValidationError`, `409 too_late` to `CancelTooLate`/`RescheduleTooLate`, `404 not_found` to `CancelNotFound`/`(nil, nil)`, `401/403` to `ErrSchedulerAuth`, `501` to `*SchedulerCapabilityError`, `400/413/422 contract_not_served` to `*ScheduleRejectedError`, and an unreachable, slow or failing gateway to `*SchedulerUnavailableError`. Its `MaybeApplied` is false only when the request provably never took effect (connection refused, or the gateway said it failed first); after a timeout or lost response to a write it is true, and a create is then safe to repeat only with `WithIdempotencyKey`. A 404 without the gateway's own `not_found` body (a wrong `BaseURL`, a proxy) is an error, never "unknown schedule". `Timeout` (default 10 s) bounds each request; the caller's context cancellation is returned as the context error, not as a gateway failure. Tokens are never put in an error message.

Tested against a real gateway (`go test -run TestSchedulingLive`): idempotency, status, reschedule, cancel, delivery through RabbitMQ with the scheduled message id, a late schedule, a lost-response retry, a gateway restart before the due time, and a broker outage across the due time (delivered after the broker returns). Runnable: `cd go && go run ./examples/scheduling_gateway`.

### Go: Hangfire (PT-642)

No Hangfire or .NET runtime in the Go service: run the gateway with `Gateway:Backend=hangfire` next to your existing Hangfire server and storage, then:

```go
provider, _ := polytransit.CreateProvider("hangfire", map[string]any{"baseUrl": "https://scheduling.internal", "token": myToken})
s, _ := polytransit.NewScheduler(polytransit.SchedulerConfig{Provider: provider, RegistryURL: "http://registry:5050"})
```

`"hangfire"`, `"native"` and `"gateway"` are the same client; the name documents which backend you expect and `s.Capabilities().Provider` reports what the gateway actually runs. Hangfire's rules apply (ADR 010): a due time is rounded up to the next second, cancel and reschedule use Hangfire's atomic state change (`CancelTooLate`/`RescheduleTooLate` when the server already took the job). After a timeout or a cancelled write (`SchedulerUnavailableError.MaybeApplied`) repeat the create with the same `WithIdempotencyKey` and you get `CreateAlreadyExists` with the original id and message id. The owner (JWT `tenant`, else `sub`) is the gateway's, so another identity cannot see or change the schedule.

Tested live (`POLYTRANSIT_GATEWAY_BACKEND=hangfire POLYTRANSIT_SCHEDULING_PROVIDER=hangfire go test -run TestSchedulingLive`): Go client, gateway, Hangfire on PostgreSQL, RabbitMQ and a consumer, including a lost-response retry, a gateway restart and a broker outage.

### Go: Quartz (PT-643)

No Quartz.NET in the Go service: run the gateway with `Gateway:Backend=quartz` against your Quartz job store (and your Quartz scheduler nodes, or `Gateway:Dispatch=true` for a small setup), then:

```go
provider, _ := polytransit.CreateProvider("quartz", map[string]any{"baseUrl": "https://scheduling.internal", "token": myToken})
s, _ := polytransit.NewScheduler(polytransit.SchedulerConfig{Provider: provider, RegistryURL: "http://registry:5050"})
```

Same client, `ScheduleID`, idempotency keys, errors and canonical envelope as the other backends. Quartz specifics a caller can observe (ADR 011): a due time already in the past, or one missed while no scheduler node ran (a misfire), is never dropped: it is dispatched as soon as a node is back, and `GetStatus` then shows `StatusDispatched` with `DispatchedAtUTC` after `DueAtUTC`. A failed dispatch retries with backoff (`Attempts` rises, the status stays `StatusScheduled`) and ends `StatusFailed`; a waiting retry can still be cancelled. Quartz idles up to 30 s between checks unless the node sets `IdleWaitTime`.

**Availability, authorization and configuration are the gateway's, separate from the messaging transport:** the Go service configures `baseUrl` and a token for the gateway, and `AMQPURL`/`RegistryURL` only for its own publishing and consuming. If the gateway is down only scheduling calls fail (`*SchedulerUnavailableError`); publishing and consuming carry on. Scheduling never replaces consumer retry.

Tested live (`POLYTRANSIT_GATEWAY_BACKEND=quartz POLYTRANSIT_SCHEDULING_PROVIDER=quartz go test -run TestSchedulingLive`): Go client, gateway, Quartz on PostgreSQL, RabbitMQ and a consumer, including a late schedule, a lost-response retry, a gateway restart and a broker outage.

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

## Quartz.NET provider (PT-613)

Package `PolyTransit.Scheduling.Quartz`, decision record [ADR 011](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/adr/011-quartz-scheduling-provider.md). Your existing Quartz job store and scheduler nodes do the timing; no PolyTransit scheduler is deployed.

```csharp
// scheduling service: Quartz on the shared job store, but no hosted service, so it dispatches nothing
services.AddMessaging(o => { o.UseRabbitMq(); o.AddPublisher<OrderCancelled>(); });
services.AddQuartz(q =>
{
    q.ConfigureScheduler(o => o.InstanceName = "orders");
    q.UsePersistentStore(s =>
    {
        s.ConfigureStore(o => o.StoreJobDataAsStrings = true);
        s.UsePostgres(connectionString);          // add the Npgsql package to your application
        s.UseSystemTextJsonSerializer();
        s.UseClustering();
    });
});
services.AddQuartzScheduling(configureScheduling: o => o.Owner = "orders");

// a scheduler node: same job store and instance name, plus messaging (it publishes)
services.AddQuartzHostedService(o => o.WaitForJobsToComplete = true);
services.AddQuartzScheduling();
```

Create Quartz's tables with [`docs/scheduling-quartz-postgres.sql`](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/scheduling-quartz-postgres.sql) or `ProvisionSchema()` on the store builder. The API is the same as above. What differs:

| Topic | Quartz provider |
|---|---|
| What Quartz stores | One durable job per schedule (group `polytransit`, name = schedule id) holding the frozen message as string-only job data under a versioned data contract (ADR 011), and one one-shot trigger at the due time. A key creates a marker job in `polytransit.idem`. |
| Cancel / reschedule / dispatch | The trigger row is the atomic claim: dispatch, cancel and reschedule each remove or replace it in Quartz's own transaction, so exactly one wins. Cancel racing the due time is either `Cancelled` and never dispatched, or `TooLate` and dispatched once. |
| Retries | A failed dispatch stores a new backed-off trigger (1 s doubling to 5 min, 10 attempts by default, `QuartzSchedulingOptions`), then the schedule is `Failed` with its error. A waiting retry can still be cancelled. |
| Clustering | `UseClustering()` on every node; each schedule fires on one. A node that dies mid-dispatch is recovered by a surviving node (`RequestRecovery`), which dispatches the same message id again (at-least-once). |
| Misfires | A trigger overdue beyond Quartz's `MisfireThreshold` (60 s) fires as soon as a scheduler is back; nothing is dropped. |
| Timing | A producer in another process cannot wake an idle node: set the node's `IdleWaitTime` (Quartz default 30 s) to about 1 s for tight timing. |
| Retry vs reschedule | A retry is automatic re-dispatch after a failure; a reschedule is you moving the due time. Both replace the trigger and both lose to a dispatcher that already claimed it. |
| Retention | Finished schedules and their idempotency keys are removed after 7 days (`Retention`, `CleanupInterval`). |

**Try it:** `POLYTRANSIT_SCHEDULING_PROVIDER=quartz POLYTRANSIT_SCHEDULING_CONNECTION="Host=postgres;Username=polytransit;Password=polytransit;Database=polytransit" docker compose --profile quartz up -d --build --wait`, then use the same `POST /schedule/...` endpoints on `localhost:5051`. Scale scheduler nodes with `--scale quartz-worker=3`. Use one provider at a time.

## Scheduling gateway: Python, TypeScript and Go (PT-614)

Services that are not .NET schedule through an authenticated HTTP/JSON gateway that fronts the native, Hangfire or Quartz provider. Decision record [ADR 012](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/adr/012-scheduling-gateway.md), full guide [docs/scheduling-gateway.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/scheduling-gateway.md), machine-readable API [`openapi.v1.json`](https://github.com/tomlazelle/PolyTransitProject/blob/main/dotnet/src/PolyTransit.SchedulingGateway/openapi.v1.json) (also at `GET /v1/openapi.json`).

```bash
curl -X POST https://scheduling.internal/v1/schedules -H "Authorization: Bearer $TOKEN" -H 'content-type: application/json' -d '{
  "kind": "event", "contract": "orders.order-cancelled", "contractVersion": "1.0",
  "dueAtUtc": "2030-01-01T00:00:00Z", "idempotencyKey": "order-42-expiry",
  "payload": { "orderId": "6f1c...", "reason": "payment window expired", "cancelledAt": "2030-01-01T00:00:00Z" } }'
# 202 {"id":"sch_...","outcome":"created","status":"scheduled","dueAtUtc":"...","messageId":"...","delivery":"not-confirmed"}
```

| Call | Result |
|---|---|
| `POST /v1/schedules` | `202` created, `200` `alreadyExists` (same key and content), `409 idempotency_conflict`, `422 contract_invalid` / `contract_not_served` |
| `GET /v1/schedules/{id}` | status (`scheduled`, `dispatching`, `dispatched`, `cancelled`, `failed`); never the payload |
| `POST /v1/schedules/{id}/cancel` | `200` `cancelled` / `alreadyCancelled`; `409 too_late` once dispatch began |
| `POST /v1/schedules/{id}/reschedule` `{"dueAtUtc"}` | `200`; `409 too_late` / `cancelled` |
| `GET /v1/capabilities` | version, backend and what it supports |

Rules to know:

* **`202` means durable, not delivered.** `dispatched` means the broker confirmed the publish. Delivery is at-least-once with the same `messageId`.
* **Instants are UTC** (`Z` or `+00:00`); a local offset is `400`.
* **Identity:** a JWT with scopes `schedules:create|read|cancel|reschedule` (or `schedules:manage`), a `namespaces` claim for the contract namespaces the caller may use, and an owner (`tenant`, else `sub`). A caller only sees its own schedules; others read as `404`. No registry access is needed by callers; the gateway needs registry read only.
* **The gateway serves only the contracts you list** (`Gateway:Contracts`), validates the payload against the registry contract, and never returns or logs it.
* **Backend:** `Gateway:Backend` = `postgres`, `hangfire` or `quartz`; workers for that engine run separately (or `Gateway:Dispatch=true` for a small setup).
* **If the gateway is down,** only scheduling calls fail; publishing and consuming are unaffected.

Clients in other languages must pass the shared files in [`conformance/scheduling/`](https://github.com/tomlazelle/PolyTransitProject/tree/main/conformance/scheduling).

**Try it:** `docker compose --profile gateway up -d --build --wait` (default backend Quartz; `POLYTRANSIT_GATEWAY_BACKEND=postgres|hangfire`), gateway on `localhost:5052` with auth disabled for the laptop demo.

## Storing large message bodies (PT-650)

By default a scheduled message is stored whole in the scheduling engine. With a **body store**, a message larger than `SchedulingOptions.InlineMaxBytes` (256 KiB by default) is written to the store first and the engine keeps only a small reference (store, key, size, SHA-256). At the due time the dispatcher reads the body back, checks size and hash, and publishes exactly the bytes that were scheduled. Providers and the gateway API are unchanged; with no store configured nothing changes. Design: [ADR 013](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/adr/013-scheduled-body-storage.md); full guide: [docs/scheduling-body-storage.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/scheduling-body-storage.md).

| Type | Package | Register |
| --- | --- | --- |
| `server-storage` (a directory or mounted volume) | `PolyTransit.Scheduling.BodyStore.FileSystem` | `AddFileSystemBodyStore(o => o.Path = ...)` |
| `azure-blob` | `PolyTransit.Scheduling.BodyStore.Azure` | `AddAzureBlobBodyStore(o => ...)` (`ServiceUri` + managed identity, or a connection string) |
| `aws-s3` (and S3-compatible) | `PolyTransit.Scheduling.BodyStore.Aws` | `AddAwsS3BodyStore(o => ...)` (standard AWS credentials; `ServiceUrl` for compatible servers) |

- **Register the same store in every process that schedules or dispatches** (your service, `Scheduler.Worker`, Hangfire server, Quartz node, gateway). A missing, changed or unconfigured body fails the dispatch (retried, then `failed`); it is never published wrong.
- **Limits:** `MaxBodyBytes` (default unlimited) refuses a larger message with `ScheduleBodyTooLargeException` (gateway: `413 body_too_large`). The gateway also limits each request with `Gateway:MaxBodyBytes` (1 MiB).
- **Gateway configuration:** `Scheduling__BodyStore__Type=inline|server-storage|azure-blob|aws-s3` plus `Path`, `Azure__*` or `Aws__*`, `InlineMaxBytes`, `MaxBodyBytes`.
- **Cleanup:** cancelling a schedule deletes its body at once. The opt-in sweeper (`AddScheduledBodySweeper`, gateway `Scheduling__BodyStore__Sweeper__Enabled=true`) removes bodies of dispatched and cancelled schedules, and of schedules the engine no longer knows after a longer grace period. Run it against the same scheduling database and store as the schedulers.
- **Health and metrics:** a configured store is part of the gateway's `/health/ready` (`AddScheduledBodyStoreCheck()` in your own service). Metrics on the `PolyTransit.Scheduling` meter: `polytransit.scheduling.body_store.operations|duration|bytes|swept`.
- **Directory deployment:** durable and shared by every process (Linux directory with the service account as owner; Windows directory with Modify rights; Docker volume, see `docker compose --profile bodystore up`; Kubernetes `ReadWriteMany` PVC with `fsGroup`).
