# Transports

PolyTransit keeps the broker behind a small provider-neutral contract (ADR 015). Each broker is its own isolated package (`PolyTransit.RabbitMQ` today; Azure Service Bus and AWS SNS/SQS planned); no provider references another or a broker SDK it does not own.

- **Capabilities** (`ITransportCapabilities`): events, consuming, commands, request/reply, event route provisioning, delayed delivery, unroutable detection, resource creation, pre-provisioned resources. Using one the transport lacks fails deterministically (at startup, or at the call) and never degrades silently.
- **Publish outcomes:** not sent, accepted, rejected, unroutable, unknown. Accepted means the broker took responsibility, not that anyone processed it; no exactly-once claim.
- **Provisioning modes:** create-if-missing, or verify-existing (no create permission needed).
- **Conformance:** a shared suite every adapter must pass (`docs/transport-conformance.md`).

See [docs/transports.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/transports.md).

## Conformance suite (PT-802)

`PolyTransit.Transport.Conformance` is a reusable test library: a provider subclasses `TransportConformanceTests` and supplies an `ITransportHarness` for its broker. It checks capability honesty, event fan-out and header fidelity, competing workers, command routing, publish outcomes (including unknown), every settlement disposition, shutdown redelivery, concurrency, provisioning modes, connection recovery and outbox dispatch through the abstract transport. RabbitMQ passes all 22 scenarios against a real broker; Azure and AWS adapters reuse it with their own harness.

See [docs/transport-conformance.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/transport-conformance.md).
