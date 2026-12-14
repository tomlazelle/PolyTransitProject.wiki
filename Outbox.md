# Transactional outbox (.NET)

Store a message in the **same local transaction** as your business change; a dispatcher publishes it after commit (at-least-once). Full guide: [docs/outbox.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/outbox.md).

## Storage-neutral API (PT-710)

```csharp
o.UseOutboxPostgres(connectionString, scope: "orders");   // scope optional; see below
...
await outbox.EnqueueAsync(tx, new OrderSubmitted(...));    // IMessageOutbox; tx = the provider's own transaction object
```

* `IMessageOutbox` does not name a database. The transaction is opaque; a foreign one throws `OutboxTransactionMismatchException` before anything is written.
* The write side (`IOutboxWriter`) is separate from the dispatcher side (`IOutboxStore`). A provider supplies both; storage is never the broker transport.
* `UseOutbox(b => b.UseProvider(...))` registers a provider; one per app, misconfiguration fails at startup. No `UseOutbox` means no outbox code and no database.
* **Scope:** applications sharing a database set different scopes so each dispatcher claims only its own messages. Default scope keeps existing behaviour.
* Existing `IPostgresOutbox` code keeps working. `OutboxEnqueueOptions` moved to `PolyTransit.Outbox`.
* Guarantees and provider rules: [ADR 014](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/adr/014-outbox-storage-providers.md).

Upgrading PostgreSQL adds an `owner` column; if the app role does not own the table, run [outbox-postgres.sql](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/outbox-postgres.sql) as a migration and pass `createSchema: false`.

## PostgreSQL provider (PT-711)

```csharp
o.UseOutbox(b => b.UsePostgres(connectionString, createSchema: false, scope: "orders"));
o.UseOutbox(b => b.UsePostgres(existingNpgsqlDataSource));   // reuse your pool; the outbox keeps its own registration
```

* `UseOutboxPostgres` and `IPostgresOutbox` still work (same thing underneath).
* Production: apply [outbox-postgres.sql](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/outbox-postgres.sql) as a migration and pass `createSchema: false`; the app role then needs no DDL rights.
* Raw Npgsql and EF Core (`GetDbTransaction()`) examples, and the kept guarantees (SKIP LOCKED claims, token fencing, redelivery with the same message id), are in [docs/outbox.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/outbox.md).

## Provider conformance suite (PT-716)

Every outbox storage provider must pass one shared suite (`PolyTransit.Outbox.Conformance`, 25 tests against the real database): atomic commit/rollback, rejection of foreign and other-database transactions, envelope preservation, scope isolation, ordering keys and poison, exclusive claims, fencing tokens, leases, concurrent dispatchers, retention, and at-least-once recovery (outage, unknown outcome, crash after the broker confirm). PostgreSQL is the first provider. To add one, subclass `OutboxProviderConformanceTests` and implement the harness hooks: [provider checklist](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/outbox-provider-conformance.md).

PostgreSQL refuses a transaction on a database with a different name (`verifyDatabase: false` to opt out, for pooler aliases).

## Dedicated dispatcher worker (PT-712)

`OutboxOptions.Mode`: `Combined` (default), `WriterOnly` (the application commits business + outbox rows, no dispatcher) and `DispatcherOnly` (a worker that reads the same outbox database, one scope, declares no message types).

```csharp
o.UseOutbox(b => b.UsePostgres(cs, scope: "orders"), x => x.Mode = OutboxMode.WriterOnly);                          // application
o.UseOutbox(b => b.UsePostgres(cs, createSchema: false, scope: "orders"), x => x.Mode = OutboxMode.DispatcherOnly);  // worker
```

* Try it: `docker compose --profile outbox up -d --build --wait`, then `POST http://localhost:5053/orders` (add `?rollback=true` to see a rollback never publish). Scale workers with `--scale outbox-worker=3`.
* Health: `AddOutboxDispatcherCheck()`. Metrics: meter `PolyTransit.Outbox` (published, retried, poisoned, claims_lost, round_errors).
* Use separate database credentials: the application inserts, the worker selects/updates/deletes with no DDL. No HTTP enqueue API exists, by design.
* Details: [docs/outbox.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/outbox.md).

## SQL Server provider (PT-713)

```csharp
o.UseOutbox(b => b.UseSqlServer(connectionString, createSchema: false, scope: "orders"));   // package PolyTransit.Outbox.SqlServer
await outbox.EnqueueAsync(sqlTransaction, new OrderSubmitted(orderId, total, now));         // same IMessageOutbox as PostgreSQL
```

* Pass the `SqlTransaction` of the connection that holds your business writes (EF Core: `(SqlTransaction)efTx.GetDbTransaction()`).
* **All times are UTC** (`SYSUTCDATETIME()`).
* Schema: [outbox-sqlserver.sql](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/outbox-sqlserver.sql), idempotent; use it as a migration with `createSchema: false`.
* Claims use `UPDLOCK, READPAST`; ordered writers serialize with `sp_getapplock`. A dispatcher round waits up to 1 s for a writer's open transaction holding an earlier row of the same ordering key, then yields nothing and retries on the next poll: keep transactions that write ordered messages short.
* Contract, endpoint and ordering key are limited to 400 characters (scope 200); longer values are rejected, never cut. The database-name guard needs `Initial Catalog`.
* Passes the shared conformance suite on a SQL Server container. Details: [docs/outbox.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/outbox.md).

## MongoDB provider (PT-714)

Package `PolyTransit.Outbox.MongoDb`: `UseOutbox(b => b.UseMongoDb(connectionString | client, "database", scope: ...))`. Enqueue with an `IClientSessionHandle` that has an active transaction (`WithTransactionAsync`); the same `IMessageOutbox` as the other providers.

- Requires a **replica set or sharded cluster** (multi-document transactions). The host fails to start otherwise; there is no non-transactional fallback.
- Claims are atomic `findOneAndUpdate` operations with server-clock (UTC) leases and token fencing.
- Writers of the same ordering key conflict (`TransientTransactionError`) instead of waiting, so use `WithTransactionAsync`, which retries.
- Script: `docs/outbox-mongodb.js`. Passes the shared conformance suite (the "other database" check is waived because a transaction belongs to the deployment).

See [docs/outbox.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/outbox.md).

## RavenDB provider (PT-715)

Package `PolyTransit.Outbox.RavenDb`: `UseOutbox(b => b.UseRavenDb(documentStore, scope: ...))`. Enqueue with your `IAsyncDocumentSession`; the message commits with the business documents in that session's `SaveChangesAsync` (one session, one database; sessions for another database are refused).

- Single-node and cluster-wide sessions both work; pass `clusterWide: true` when your writers use cluster-wide sessions.
- Claims use change-vector optimistic concurrency plus a claim token.
- Writers of the same ordering key conflict at `SaveChangesAsync`; retry the unit of work. Order comes from the key state document, never identities/HiLo.
- Times are UTC from the dispatcher process clock; keep dispatcher clocks synchronized.
- Scope names must differ by more than case.

See [docs/outbox.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/outbox.md).

## Python, TypeScript and Go

Python ([guide](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/outbox-python.md)) TypeScript ([guide](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/outbox-typescript.md)) and Go ([guide](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/outbox-go.md)) have a PostgreSQL outbox on the **same `polytransit_outbox` table and versioned stored functions** as .NET, separated by a mandatory non-empty scope.

```ts
const writer = new PostgresOutboxWriter("orders", messaging);   // after await messaging.loadContracts()
await client.query("BEGIN");                                     // your pg client, not a Pool
await writer.enqueueEvent(client, "orders.order-submitted", payload);
await client.query("COMMIT");
// worker: new OutboxDispatcher(new PostgresOutboxStore("orders", pool), transport).start()
```

At-least-once, same message id on a retry; validation against the registry is mandatory; broker outages are not charged against `maxAttempts`; none of them writes ordering keys. Never share a scope name between services of different SDKs.

```go
writer, _ := polytransit.NewOutboxWriter("orders", m)             // after m.LoadContracts(ctx)
tx, _ := db.BeginTx(ctx, nil)                                     // your *sql.Tx
_, err := writer.EnqueueEvent(ctx, polytransit.SQLTx(tx), "orders.order-submitted", payload)
err = tx.Commit()
// worker: polytransit.NewOutboxDispatcher(store, transport, polytransit.OutboxOptions{}, nil), then d.Start(ctx)
```
