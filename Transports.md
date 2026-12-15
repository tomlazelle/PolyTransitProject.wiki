# Transports

PolyTransit keeps the broker behind a small provider-neutral contract (ADR 015). Each broker is its own isolated package (`PolyTransit.RabbitMQ` today; Azure Service Bus events and commands, and AWS SNS/SQS events and commands today); no provider references another or a broker SDK it does not own.

- **Capabilities** (`ITransportCapabilities`): events, consuming, commands, request/reply, event route provisioning, delayed delivery, unroutable detection, resource creation, pre-provisioned resources. Using one the transport lacks fails deterministically (at startup, or at the call) and never degrades silently.
- **Publish outcomes:** not sent, accepted, rejected, unroutable, unknown. Accepted means the broker took responsibility, not that anyone processed it; no exactly-once claim.
- **Provisioning modes:** create-if-missing, or verify-existing (no create permission needed).
- **Conformance:** a shared suite every adapter must pass (`docs/transport-conformance.md`).

See [docs/transports.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/transports.md).

## Conformance suite (PT-802)

`PolyTransit.Transport.Conformance` is a reusable test library: a provider subclasses `TransportConformanceTests` and supplies an `ITransportHarness` for its broker. It checks capability honesty, event fan-out and header fidelity, competing workers, command routing, publish outcomes (including unknown), every settlement disposition, shutdown redelivery, concurrency, provisioning modes, connection recovery and outbox dispatch through the abstract transport. RabbitMQ passes all 22 scenarios against a real broker; Azure and AWS adapters reuse it with their own harness.

See [docs/transport-conformance.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/transport-conformance.md).

## Azure Service Bus events (PT-803)

`PolyTransit.AzureServiceBus` is an isolated package: one topic per event contract, one subscription per application, peek-lock settlement with SDK lock renewal. Retry and defer are scheduled copies addressed to the originating application (`x-target-application`), so other subscribers never see them. Invalid and fault messages are dead-lettered with a reason.

- **Capabilities:** events and consuming only; commands, request/reply, delayed delivery and unroutable detection are not declared and fail explicitly.
- **Provisioning:** `VerifyExisting` by default (no manage rights needed); `CreateIfMissing` requires `UseManagementApi`.
- **Limits:** subscription names up to 50 characters, topic names up to 260.
- **Tests:** passes the shared conformance suite against the Service Bus emulator; an optional real-namespace suite runs when `POLYTRANSIT_ASB_CONNECTION_STRING` is set.

See [docs/azure-service-bus.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/azure-service-bus.md) and ADR 016.

## Azure Service Bus commands (PT-804)

The Azure transport also carries point-to-point commands. A command to endpoint `billing` goes to the queue `billing/<contract>._command` (the `/` keeps endpoint and contract unambiguous); the workers of `billing` compete on it, so each command is handled once.

- **Missing endpoint:** Service Bus refuses a send to a queue that does not exist, reported as `EndpointNotFoundException` (unroutable); the Azure counterpart of RabbitMQ's returned mandatory publish. Once the queue exists, a send is accepted whether or not a worker is running.
- **Who creates the queue:** the receiving application at startup (`VerifyExisting` fails naming it; `CreateIfMissing` creates it). Senders need only Send rights and never create queues.
- **Settlement:** same as events (retry/defer by scheduled copy, dead-letter reasons `fault`/`invalid`, abandon on shutdown). Request/response is still unsupported.

See [docs/azure-service-bus.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/azure-service-bus.md).

## Azure Service Bus reliability (PT-805)

- **Two counters, no conflict:** PolyTransit's retry count (`x-retry-count`) governs handler failures, each retry being a fresh scheduled copy. The broker's max delivery count governs infrastructure failures (crash, lost lock, an exception escaping the handler): the message is abandoned after a 1 second pause and dead-lettered with reason `MaxDeliveryCountExceeded`. Both end in a dead-letter queue; nothing is dropped silently.
- **Dead-letter queue:** `fault` and `invalid` messages keep their `x-message-id`, correlation, body and diagnostic properties (`x-error-*` / `x-invalid-*`, UTC). Replay to the same entity with the same message id and without the retry/failure properties; the inbox suppresses a message that was in fact processed.
- **Locks:** renewed while a handler runs; a lost lock redelivers the same message id, so use the inbox for duplicate suppression.
- **Operations:** alert on dead-letter depth and `lock_lost`; give identities Data Sender and Data Receiver on their own entities (a retry is a send); migrate topology by creating new, switching, draining, then deleting.
- Native Azure scheduled messages are not the scheduling API.

See [docs/azure-service-bus.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/azure-service-bus.md).

## AWS SNS/SQS events (PT-806)

`PolyTransit.AwsSnsSqs` is an isolated package: one SNS topic per event contract and one SQS Standard queue per application and contract, subscribed with **raw message delivery**, so the queue message body is the canonical envelope. Workers of one application compete on its queue; each application has its own queue and so its own copy.

- **Headers:** all PolyTransit headers travel in one message attribute (`polytransit-headers`), because AWS allows only ten. The canonical id is `x-message-id`; SNS and SQS ids are provider ids and are never used for deduplication.
- **Names:** `.` / `/` / `_` are escaped (`_p`, `_s`, `_u`) so two contracts never collide, behind a prefix (default `pt-`). Queue `pt-billing__orders_porder-submitted`, parking queue `...__dlq`.
- **Provisioning:** `VerifyExisting` (default) checks the topic, queue, parking queue and subscription (raw delivery on) at startup; `CreateIfMissing` creates them with the queue policy that lets only that topic send.
- **Receiving:** long polling, visibility extended while a handler runs (SQS has no lock renewal), retry as a delayed copy (whole seconds, at most 15 minutes), `Fault`/`Invalid` and foreign messages written to the parking queue with a reason.
- **Capabilities:** events and consuming only. Commands, request/reply, FIFO and scheduling are not supported.
- **Tests:** conformance suite plus AWS tests against LocalStack 4.4 (the last community image that starts without an account token); a real-AWS smoke test is gated on `POLYTRANSIT_AWS_SMOKE=1`.

See [docs/aws-sns-sqs.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/aws-sns-sqs.md).

## AWS SQS commands (PT-807)

The AWS transport also carries point-to-point commands. A command to endpoint `billing` goes straight to the SQS Standard queue `pt-billing__<contract>__cmd` by `SendMessage`; **SNS is never involved**, so a command can never be fanned out or published as an event. The workers of `billing` compete on it.

- **Missing endpoint:** SQS refuses the queue lookup, reported as `EndpointNotFoundException` (unroutable) naming the queue. Once the queue exists, a send is accepted whether or not a worker runs.
- **Who creates the queue:** the receiving application at startup (`VerifyExisting` fails naming it; `CreateIfMissing` creates it and its parking queue). Senders need only `sqs:GetQueueUrl` and `sqs:SendMessage`.
- **Cross-account:** `CommandQueueOwnerAccountId` addresses another account's endpoints (the queue policy must allow `sqs:GetQueueUrl` and `sqs:SendMessage`); it applies to every command the application sends.
- **At-least-once:** each delivery goes to one worker, but SQS Standard can deliver a command more than once with the same `x-message-id`. There is no exactly-once processing; use the inbox or idempotent handlers.
- Settlement, visibility extension and parking are the same as for events. FIFO and request/reply are not supported.

See [docs/aws-sns-sqs.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/aws-sns-sqs.md).

## AWS SNS/SQS reliability (PT-808)

- **Two counters, no conflict:** PolyTransit's retry count (`x-retry-count`) governs handler failures, each retry being a fresh delayed copy (whole seconds, at most 15 minutes). SQS's receive count with the redrive policy (`MaxReceiveCount`, default 10) governs infrastructure failures: a message is released after a 1 second pause and moved to the parking queue after that many receives. Both end in the parking queue; nothing is dropped silently.
- **Parking queue:** `fault`, `invalid` and `unrecognized` messages carry a reason attribute and the diagnostic headers (`x-error-*` / `x-invalid-*`, UTC). Messages moved by SQS redrive arrive with the original body and headers but no reason; telling more apart needs your logs or admin tooling.
- **Visibility:** extended while a handler runs; if an extension fails or `MaxVisibilityExtension` is exceeded, the message is delivered again with the same id, so use the inbox for duplicates.
- **Replay:** send the parked body and headers (minus `x-retry-*`, `x-error-*`, `x-invalid-*`) to the *same queue* (never the topic) with the same `x-message-id`, then delete the parked copy; the guide has a script.
- **Monitoring:** `polytransit.aws.parking_depth{queue}` gauge (`ParkingDepthInterval`, needs `sqs:GetQueueAttributes` on parking queues), CloudWatch backlog and age, `IsConnected` health.
- **IAM:** least-privilege JSON in the guide; scope to the `pt-` prefix, keep `CreateIfMissing` rights out of production identities.
- **Excluded:** FIFO, native scheduling, request/response, broker-level unroutable detection.

See [docs/aws-sns-sqs.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/aws-sns-sqs.md).

## Python

The Python SDK has the same transport split as .NET: `Messaging` owns validation, envelopes, retry policy, the inbox and handler dispatch, and an adapter owns the broker. `Messaging(..., amqp_url=...)` builds the RabbitMQ adapter as before. `Messaging(..., transport=my_transport)` uses any adapter. Capabilities are checked when you declare a contract, and `InMemoryTransport` is a broker-free test double. The full guide is in `docs/transports.md` in the repository.

## TypeScript

The TypeScript SDK has the same transport split. `new Messaging({ amqpUrl })` builds the RabbitMQ adapter as before; `new Messaging({ transport })` uses any adapter. Unsupported capabilities throw `UnsupportedTransportCapabilityError` when declared, and `InMemoryTransport` is a broker-free test double. See `docs/transports.md` in the repository.

## Go

The Go SDK has the same transport split. `polytransit.New(Config{AMQPURL})` builds the RabbitMQ adapter as before; `Config{Transport: t}` uses any adapter. Unsupported capabilities return an `UnsupportedCapabilityError` when declared, and `InMemoryTransport` is a broker-free test double. See `docs/transports.md` in the repository.

## Python: Azure Service Bus events and commands (PT-930, PT-931)

`pip install "polytransit[azure]"`, then pass the adapter as the transport. Same topic and subscription names and wire format as the .NET adapter, so Python and .NET services interoperate.

```python
from polytransit.azure_servicebus import AzureServiceBusOptions, AzureServiceBusTransport

transport = AzureServiceBusTransport("billing", AzureServiceBusOptions(connection_string="Endpoint=sb://..."))
m = Messaging("billing", transport=transport, registry_url="https://registry.example.com")
```

`VERIFY_EXISTING` (default, no admin rights) or `CREATE_IF_MISSING`; events and commands (request/reply and notifications fail explicitly). A command goes to the queue `<endpoint>/<contract>._command`; the receiving application verifies or creates it, and a send to a missing queue raises `EndpointNotFoundError`. Details: [azure-service-bus-python.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/azure-service-bus-python.md).

### Python Azure reliability (PT-932)

Settlement follows the .NET mapping: `Retry`/`Defer` schedule a copy (`Defer` spends no attempt), `Fault`/`Invalid` dead-letter (diagnostics in the description), `Discard` parks nothing; an escaping failure is abandoned until the broker's delivery limit dead-letters it as `MaxDeliveryCountExceeded`. Locks are renewed while a handler runs; a lost lock redelivers with the same message id (use the inbox). `transport.stats` exposes counters. The Python outbox dispatches through the adapter. Details: [azure-service-bus-python.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/azure-service-bus-python.md#reliability-how-settlement-maps-to-service-bus).

## Python: AWS SNS/SQS events and commands (PT-940, PT-941)

`pip install "polytransit[aws]"`, then pass the adapter as the transport. Same SNS topic and SQS queue names (`pt-` prefix, escaped contract names, `__dlq` parking queue), raw message delivery and `polytransit-headers` attribute as the .NET adapter, so Python and .NET services interoperate.

```python
from polytransit.aws_sns_sqs import AwsSnsSqsOptions, AwsSnsSqsTransport

transport = AwsSnsSqsTransport("billing", AwsSnsSqsOptions(region="eu-west-1"))   # credentials: the usual AWS chain
```

`VERIFY_EXISTING` (default, no admin credentials) or `CREATE_IF_MISSING`; one copy per subscribed application, competing workers per queue, visibility extension while a handler runs. Events and commands (point-to-point SQS queues); request/reply, notifications and FIFO fail explicitly. Tested against LocalStack; no real-cloud run is recorded. Details: [aws-sns-sqs-python.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/aws-sns-sqs-python.md).

A command goes straight to the SQS queue `<prefix><endpoint>__<contract>__cmd` (no SNS); the receiving application verifies or creates it, and a send to a missing queue raises `EndpointNotFoundError` (never created, never an event). Workers of one endpoint compete; delivery is at-least-once (use the inbox).

### Python AWS reliability (PT-942)

Settlement follows the .NET mapping: `Retry`/`Defer` send a delayed copy to the same queue (`Defer` spends no attempt), `Fault`/`Invalid` go to the parking queue with a reason attribute, `Discard` parks nothing; an escaping failure is released until SQS redrives it to the parking queue after `max_receive_count` (without a reason attribute). SQS has no lock renewal, so the transport extends visibility while a handler runs; a handler that outlives it is redelivered with the same message id (use the inbox). `transport.stats` exposes counters. The Python outbox dispatches through the adapter; the .NET standalone dispatcher is not run against it. Details: [aws-sns-sqs-python.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/aws-sns-sqs-python.md#reliability-how-settlement-maps-to-sqs).

## TypeScript: Azure Service Bus events (PT-933)

`npm install @azure/service-bus`, then pass the adapter from the separate entry point `polytransit/azure-servicebus` as the transport. Same topic and subscription names and wire format as the .NET and Python adapters, so TypeScript, Python and .NET services interoperate. `import "polytransit"` never loads an Azure SDK.

```ts
import { AzureServiceBusTransport } from "polytransit/azure-servicebus";

const transport = new AzureServiceBusTransport("billing", { connectionString: "Endpoint=sb://..." });
const m = new Messaging({ applicationName: "billing", transport });
```

`verify-existing` (default, no admin rights) or `create-if-missing`; events only: commands, request/reply and notifications fail explicitly. A missing topic is *not sent* (`TransportResourceMissingError`). Details: [azure-service-bus-typescript.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/azure-service-bus-typescript.md).

## TypeScript: Azure Service Bus commands (PT-934)

`AzureServiceBusTransport` also sends and handles point-to-point commands: `m.sends(contract)` / `m.send(contract, endpoint, payload)` and `m.handles(contract, handler)`.

- **Queue**: one per endpoint and contract, `<endpoint>/<contract>._command` (the .NET name). Workers of the endpoint compete; a command is never fanned out as an event.
- **Ownership**: the receiving application creates (`create-if-missing`) or verifies (`verify-existing`, startup fails naming the queue) its queue. A sender needs only Send, never creates a queue, and a missing queue is `EndpointNotFoundError` (unroutable).
- **Accepted vs handled**: `send` resolves when the broker holds the command; handling is later. A timeout is an unknown outcome.
- **Settlement**: retry copies return to the same queue; invalid or repeatedly failing commands are dead-lettered on the queue's dead-letter queue. At-least-once; the inbox suppresses duplicates.
- Request/response and native scheduling stay unsupported. Tested on the Service Bus emulator; no real-cloud run recorded.

Guide: `docs/azure-service-bus-typescript.md`.

## TypeScript: Azure Service Bus reliability and outbox (PT-935)

No adapter change was needed; the settlement mapping is now proven against the emulator (`azure-servicebus-reliability.test.ts`).

- **Dispositions**: ack and discard complete; retry and defer schedule a copy then complete (retry advances `x-retry-count`, defer does not; the canonical `x-message-id` is stable); fault and invalid dead-letter with reason and diagnostics; an escaped failure is abandoned until the broker's delivery limit dead-letters it (`MaxDeliveryCountExceeded`), never silently lost.
- **Locks**: the lock is renewed while a handler runs; a handler that outlives it is redelivered under the same id and counted in `stats.lockLost`.
- **Duplicates and replay**: the inbox runs a handler once for a message delivered twice; a replayed dead letter keeps its id and gets a full set of attempts.
- **Outbox**: the PostgreSQL outbox dispatches through the adapter under the stored message id; an unknown outcome leaves the row pending and the retry reuses the id; a dispatcher that dies after the broker accepted a row publishes it again under the same id (consumer sees it twice, the inbox once).
- Gaps: the .NET standalone dispatcher is not run against it, no replay tool or meter, no real-cloud run recorded.

## TypeScript: AWS SNS/SQS events (PT-943)

New optional entry point `polytransit/aws-sns-sqs` (`AwsSnsSqsTransport`); peers `@aws-sdk/client-sns`, `@aws-sdk/client-sqs`, `@aws-sdk/client-sts`. `import "polytransit"` never loads an AWS SDK.

- **Mapping**: one SNS topic per event contract (`pt-` + escaped name), one SQS queue per application and contract (`pt-<app>__<contract>`, plus a `__dlq` parking queue), raw message delivery, every header in the single `polytransit-headers` attribute: the same names and wire format as .NET and Python. Workers of one application compete on its queue; each application gets its own copy.
- **Provisioning**: `verify-existing` (default, no admin credentials) names anything missing at startup; `create-if-missing` builds topic, queues, redrive policy, queue policy and a raw subscription, and never alters an existing queue.
- **Outcomes**: missing topic, throttling, expired credentials, not started = not sent; not authorized or invalid = rejected; timeout or server error = unknown.
- **Consuming**: long polling, visibility extended at half its length while a handler runs, retry/defer copies with `x-retry-count`, invalid/fault parked with a reason attribute, unrecognised messages parked, stop releases in-flight messages.
- Tested on LocalStack 4.4 in CI; a real-AWS test is gated and no real-cloud run is recorded. Commands (PT-944) and outbox/recovery (PT-945) come next.

Guide: `docs/aws-sns-sqs-typescript.md`.

## TypeScript: AWS SNS/SQS commands (PT-944)

`AwsSnsSqsTransport` also sends and handles point-to-point commands: `m.sends(contract)` / `m.send(contract, endpoint, payload)` and `m.handles(contract, handler)`.

- **Queue**: one SQS queue per endpoint and contract, `<prefix><endpoint>__<contract>__cmd` (the .NET name), no SNS. Workers of the endpoint compete; a command is never fanned out as an event or delivered to another endpoint.
- **Ownership**: the receiving application creates (`create-if-missing`) or verifies (`verify-existing`, startup fails naming the queue) its queue and parking queue. A sender needs only `sqs:GetQueueUrl` and `sqs:SendMessage`, never creates a queue, and a missing queue is `EndpointNotFoundError` (unroutable). `commandQueueOwnerAccountId` covers an endpoint in another account.
- **Outcomes**: a failed queue lookup sent nothing, so it is not sent (or rejected for a definite refusal); a timeout on the send itself is unknown. Accepted means SQS holds the command, not that it was handled.
- **Settlement**: retry/defer copies return to the same queue; invalid/fault commands go to the parking queue. At-least-once; the inbox suppresses duplicates by message id.
- Request/response and scheduling stay unsupported. Tested on LocalStack in CI; no real-cloud run recorded.

Guide: `docs/aws-sns-sqs-typescript.md`.

## TypeScript: AWS SNS/SQS reliability and outbox (PT-945)

The TypeScript AWS adapter's settlement is tested against LocalStack and PostgreSQL: each disposition maps to its SQS operation with `x-retry-count` and the canonical message id preserved, visibility is extended while a handler runs, an expired visibility redelivers under the same id, an escaped failure is redriven to the `__dlq` parking queue after `maxReceiveCount`, a replayed parked message keeps its identity, and the inbox suppresses duplicates. A paused broker makes a publish *unknown* and recovers. The PostgreSQL outbox dispatches through the adapter, reusing the stored message id after an unknown outcome or a dispatcher crash.

Fix: the AWS SDK only warns on a request timeout, so the clients now throw; a call is bounded by `(maxRetries + 1) × operationTimeoutMs`.

Limits: the reliability tests run on event queues, the .NET standalone outbox dispatcher is not run against the adapter, and there is no real-cloud run. Guide: `docs/aws-sns-sqs-typescript.md`.

## Go: Azure Service Bus events (PT-936)

The Go SDK has an optional Azure Service Bus adapter for events in its own module, `go/azureservicebus` (the core module lists no Azure SDK). It uses the .NET entity names and wire format: topic = contract name, subscription = application name, broker `MessageId` = `x-message-id`, headers as application properties. It gives one copy per subscribed application, competing workers per application, `VerifyExisting` (default, Send and Listen rights) or `CreateIfMissing`, the neutral publish outcomes (a missing topic is not sent, a timeout unknown), lock renewal and basic settlement. Tested against the Service Bus emulator in CI.

Limits: events only (commands are PT-937, the outbox and recovery tests PT-938); schema validation is not exercised through the adapter in its tests; a gated real-namespace test exists and no real-cloud run is recorded; the module is not published for `go get` yet because a nested module needs its own tag. Guide: `docs/azure-service-bus-go.md`.

## Go: Azure Service Bus commands (PT-937)

The Go Azure Service Bus module (`go/azureservicebus`) also carries point-to-point commands: `m.Send(...)` / `m.Handles(...)` over queues `<endpoint>/<contract>._command` (the .NET name). Workers of an endpoint compete on the queue, a command is never fanned out as an event, and a missing queue is `EndpointNotFoundError` (unroutable): a sender never creates a queue, and a handler's startup on a missing queue fails naming it (`CreateIfMissing` creates the receiver's queue). `Send` returns when Service Bus has taken the command, not when it was handled; delivery is at-least-once and the inbox runs a duplicate once. Tested against the emulator, including the .NET wire format; no real-cloud run is recorded.

Limits: request/response, notifications and scheduling are unsupported; the outbox and recovery tests are PT-938; the module is not published for `go get` yet. Guide: `docs/azure-service-bus-go.md`.

## Go: Azure Service Bus reliability and outbox (PT-938)

The Go Azure Service Bus module's settlement is tested against the emulator and PostgreSQL: each disposition maps to its Service Bus operation with `x-retry-count` and the canonical message id preserved, the transport renews locks (the Go SDK does not), a handler that outlives its lock is redelivered under the same id and the lost lock counted, a delivery that cannot be settled is abandoned until the broker dead-letters it at its delivery limit, a replayed dead letter keeps its identity, and a paused broker makes a publish unknown and recovers. The PostgreSQL outbox dispatches through the adapter, reusing the stored message id after an unknown outcome or a dispatcher crash.

Change: the Go outbox now charges a missing broker resource (a topic nobody created) against `MaxAttempts`, like TypeScript and Python, so such a row ends as poison instead of retrying for ever; an unreachable broker is still not charged.

Limits: the .NET standalone outbox dispatcher is not run against the adapter, no real-cloud run is recorded, there is no Go replay tool or meter, and the module is not published for `go get` yet. Guide: `docs/azure-service-bus-go.md`.

## Go: AWS SNS/SQS events (PT-946)

The Go SDK has an optional AWS SNS/SQS adapter for events in its own module, `github.com/tomlazelle/PolyTransitProject/go/awssnssqs`, so a RabbitMQ-only `go.mod` lists no AWS SDK (not published for `go get` until nested modules are tagged).

```go
transport, _ := awssnssqs.New("billing", awssnssqs.Options{Region: "eu-west-1"}) // usual AWS credential chain
m, _ := polytransit.New(polytransit.Config{ApplicationName: "billing", Transport: transport})
```

It uses the .NET names (`pt-` topics, `pt-<app>__<contract>` queues, `__dlq` parking queue), raw message delivery and the single `polytransit-headers` attribute, so Go, .NET, Python and TypeScript interoperate. One copy per subscribed application, competing workers per queue. `VerifyExisting` (default) needs no admin permission and fails the start naming anything missing; `CreateIfMissing` creates topic, queues and subscription and never alters an existing queue. Publish outcomes are neutral: missing topic and throttling are not sent, authorization and 4xx are rejected, timeouts are unknown. Commands (PT-947), reliability and the outbox (PT-948) follow; request/reply, notifications, scheduling and FIFO are refused. Tested against LocalStack 4.4; no real-cloud run is recorded. Guide: `docs/aws-sns-sqs-go.md`.

## Go: AWS SNS/SQS commands (PT-947)

`m.Sends(...)` / `m.Send(ctx, contract, endpoint, payload)` and `m.Handles(...)` work over the `go/awssnssqs` module. A command goes straight to one SQS queue, `<prefix><endpoint>__<contract>__cmd` (the .NET name), never through SNS, so event subscribers never see it; workers of an endpoint compete and each command goes to exactly one.

A missing queue is `EndpointNotFoundError` (unroutable) and a sender never creates it; the receiving application creates (`CreateIfMissing`: queue plus parking queue, no topic or subscription) or verifies (`VerifyExisting`) it, so a typo creates nothing. A denied lookup is rejected, not "missing"; `Options.CommandQueueOwnerAccountID` reaches a queue in another account. `Send` returns when SQS accepted the message, not when the handler ran; delivery is at-least-once and the core inbox runs a duplicate once. Request/reply and scheduling stay unsupported; settlement hardening and the outbox are PT-948. Tested against LocalStack 4.4 (including the .NET wire format both ways); no real-cloud run is recorded. Guide: `docs/aws-sns-sqs-go.md`.

## Go: AWS SNS/SQS reliability and outbox (PT-948)

The Go AWS adapter's settlement maps to SQS operations like the .NET, Python and TypeScript adapters: `Ack`/`Discard` delete; `Retry` and `Defer` send a copy with a delivery delay (`Retry` advances `x-retry-count`, `Defer` does not) and then delete; `Fault` and `Invalid` go to the `__dlq` parking queue with `polytransit-parked-reason` and diagnostics; a delivery that cannot be settled is released and SQS's own redrive parks it at `MaxReceiveCount`. The copy is written before the original is deleted, so a crash duplicates rather than loses; the canonical message id never changes.

While a handler runs its visibility timeout is extended; one that outlives it is redelivered under the same id (the inbox suppresses the duplicate). A replayed parked message keeps its identity and gets a full set of attempts. A paused or unreachable AWS makes a publish unknown or not sent, `IsReady` goes false for ten seconds (publishing and receiving tracked separately) and the SDK recovers by itself. The Go PostgreSQL outbox dispatches through the adapter under the stored message id; an unknown outcome leaves the row pending, a missing topic is charged against `MaxAttempts`. Tested against LocalStack and PostgreSQL; the .NET standalone outbox worker is not run against it and no real-cloud run is recorded. Guide: `docs/aws-sns-sqs-go.md`.
