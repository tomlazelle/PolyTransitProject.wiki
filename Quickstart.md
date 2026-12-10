# Quickstart: define, publish, consume

Each guide is short and does the same three things with the same contract, so the SDKs can talk to each other:

0. **Register** the contract. Validation needs one; register it first.
1. **Define** a message (a contract).
2. **Publish** it.
3. **Consume** it.

| Language | Guide |
| --- | --- |
| .NET 10 | [dotnet.md](Quickstart-DotNet) |
| Python 3.11+ | [python.md](Quickstart-Python) |
| TypeScript / Node 20+ | [typescript.md](Quickstart-TypeScript) |
| Go 1.26+ | [go.md](Quickstart-Go) |

## Before you start: the contract and a local broker

A message is defined by a **contract**: a JSON Schema file, the same for every language. Contracts live in
[`contracts/`](https://github.com/tomlazelle/PolyTransitProject/tree/main/contracts) as `<domain>/<name>/<version>.json`. This is the one used below
(`contracts/orders/order-submitted/1.0.json`):

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "orders.order-submitted:1.0",
  "type": "object",
  "additionalProperties": false,
  "required": ["orderId", "total", "submittedAt"],
  "properties": {
    "orderId": { "type": "string", "format": "uuid" },
    "total": { "type": "number", "minimum": 0 },
    "submittedAt": { "type": "string", "format": "date-time" }
  }
}
```

Start RabbitMQ and the Contract Registry (for local development the registry seeds everything in `contracts/` at startup; real deployments register contracts from CI first, see [Contract Lifecycle](Contract-Lifecycle)):

```bash
docker compose up -d rabbitmq contract-registry
```

To add your own contract, put a new file in `contracts/` and restart the registry, or `POST /contracts` to it with
`{"name": "...", "version": "1.0", "schemaType": "json-schema", "schemaVersion": "2020-12", "schema": { ... }}`.
Versions are immutable: change a contract by adding a new version.

Every program below uses these settings (all SDKs read the same values):

| Setting | Local value |
| --- | --- |
| Registry URL | `http://localhost:5050` |
| AMQP URL | `amqp://guest:guest@localhost:5672/` |
| Application name | any name unique to your app; it names your queues (`<app>.<contract>`) |

## Validation needs a registered contract

A message can only be validated against a contract that **exists in the registry**, so register it first (locally the registry seeds
`contracts/`; in a real system CI registers it, see [Contract Lifecycle](Contract-Lifecycle)). Declare a contract the normal way and the
SDK loads it at startup and **fails startup** if it is not registered.

You may also publish and consume **without** a registered contract. That is an explicit opt-in, per contract, and means **no
validation at all**: nothing is fetched from the registry, and a message is delivered as long as it is valid JSON in the standard
envelope (the registry URL is then not needed either). The SDK logs a warning at startup for each such contract. The wire format is the
same, so validated and unvalidated applications interoperate; a receiver that does validate checks what it receives.

| SDK | Opt in (leave it out to require registration) |
| --- | --- |
| .NET | `options.AllowUnvalidated<OrderSubmitted>()` |
| Python | `m.publishes("orders.order-submitted:1.0", validate=False)`, likewise `consumes`, `sends`, `handles`, `requests`, `responds` |
| TypeScript | `m.publishes("orders.order-submitted:1.0", { validate: false })`, likewise the others |
| Go | `m.Publishes("orders.order-submitted:1.0", polytransit.Unvalidated())`, likewise the others |

Use it for prototypes or while a contract is still being designed; register the contract and remove the opt-in to get validation.

What you get for free **with a registered contract**: the payload is validated against the contract **before** it is published (an invalid one raises
and never reaches the broker), and again **before** your handler runs (an invalid inbound message goes to
`<queue>._invalid`). A handler that throws is retried with a delay, then moved to `<queue>._error`.

Next: [delivery semantics](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/delivery-semantics.md), [idempotent consumers](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/idempotency.md),
[inspecting and replaying failures](Operations), and the [wire protocol](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/protocol.md).
