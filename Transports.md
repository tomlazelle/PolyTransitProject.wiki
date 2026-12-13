# Transports

PolyTransit keeps the broker behind a small provider-neutral contract (ADR 015). Each broker is its own isolated package (`PolyTransit.RabbitMQ` today; Azure Service Bus events and commands today; AWS SNS/SQS planned); no provider references another or a broker SDK it does not own.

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
