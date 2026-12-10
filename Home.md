# PolyTransit

A language-neutral, contract-governed messaging framework over RabbitMQ. SDKs for .NET, Python, TypeScript and Go share one wire protocol and one conformance suite. Source: [repository](https://github.com/tomlazelle/PolyTransitProject/blob/main/README.md).

## Guides (this wiki)

* **Start here:** [Quickstart](Quickstart), then [.NET](Quickstart-DotNet), [Python](Quickstart-Python), [TypeScript](Quickstart-TypeScript) or [Go](Quickstart-Go)
* **Running it:** [Topology](Topology), [Operations](Operations), [Observability](Observability), [Benchmarks](Benchmarks)
* **Contracts:** [Contract Catalog](Contract-Catalog), [Contract Lifecycle](Contract-Lifecycle), [Contract CI](Contract-CI), [Code Generation](Code-Generation), [Contract Refresh](Contract-Refresh), [Contract Notifications](Contract-Notifications)

## Specifications (in the repository, reviewed with the code)

* [Wire protocol](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/protocol.md) and [delivery semantics](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/delivery-semantics.md)
* [Commands](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/commands.md), [request/response](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/request-response.md), [idempotency](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/idempotency.md), [outbox](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/outbox.md)
* [Compatibility](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/compatibility.md) and [registry security](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/registry-security.md)
* [Architecture decisions](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/adr), [conformance suite](https://github.com/tomlazelle/PolyTransitProject/blob/main/conformance/README.md), [roadmap](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/ROADMAP.md), [changelog](https://github.com/tomlazelle/PolyTransitProject/blob/main/CHANGELOG.md)

The specifications stay in the repository on purpose: they change through pull requests together with the code and the conformance vectors. This wiki holds the how-to guides.
