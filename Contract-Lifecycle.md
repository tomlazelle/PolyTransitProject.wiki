# Contract lifecycle: from a schema file to a first message

PolyTransit is **schema-first**. A contract is a JSON Schema file in version control; it is reviewed in a pull request, registered by
CI, and only then used by services. This page is the one authoritative workflow. The decision record is
[ADR 007](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/adr/007-schema-first-contract-lifecycle.md).

```
 author a file ──> PR: lint + compatibility + dry run ──> review by the contract owner ──> merge
                                                                                              │
 first message <── deploy services <── verify (same content, hash) <── publish (CI, scoped token)
```

## The rules

* The file `contracts/<domain>/<message-name>/<version>.json` is the source of truth, not a .NET class or any SDK type. Nothing about
  CLR types appears in the registry or on the wire.
* Identity is `<namespace>.<message-name>:<explicit-version>`, for example `orders.order-submitted:1.0`. The namespace is the part before
  the first dot. There are no automatically assigned version numbers.
* **Published versions are immutable.** Re-registering identical content is idempotent. Different content for the same version is a conflict. To
  change a contract, add a new version.
* **Registering is a pipeline step, before deployment.** Services never register contracts and the SDKs never create a missing one. A message can be validated only against a registered contract; pub/sub without one is allowed only as an explicit opt-in with no validation (see below).
* **Runtime clients are read-only.** At startup a service downloads the exact versions it declares, caches the validators and validates
  locally. No message causes a registry request.
* **A new version does not change what a running client accepts.** A consumer accepts its declared version, plus versions you list
  explicitly (`AcceptContractVersions`, `accept_versions`, ...). Registering `1.1` leaves a `1.0` consumer exactly as it was.

## 1. Author the contract

Create `contracts/orders/order-submitted/1.0.json`:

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

`$id` must equal the identity the path defines; `$schema` must be 2020-12. A change to an existing contract is a **new file**
(`1.1.json`), never an edit.

## 2. Check it locally and in the pull request

```bash
polytransit-contracts lint                                   # offline: path, identity, JSON Schema validity
polytransit-contracts compatibility --registry-url $URL      # against the published predecessor (read-only)
polytransit-contracts publish --dry-run --registry-url $URL  # every check publication makes; stores nothing
```

[.github/workflows/contracts.yml](https://github.com/tomlazelle/PolyTransitProject/blob/main/.github/workflows/contracts.yml) runs these on every pull request that touches `contracts/`,
against a throwaway registry holding the base branch's contracts. Details: [Contract CI](Contract-CI) and [compatibility](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/compatibility.md).

## 3. Review

The pull request is the approval. Require the contract owner in `CODEOWNERS` for `/contracts/<domain>/`, and make the *Contracts* check
required. There is no approval UI: merge is the approval.

## 4. Publish (CI, after merge)

[.github/workflows/contracts-publish.yml](https://github.com/tomlazelle/PolyTransitProject/blob/main/.github/workflows/contracts-publish.yml) runs on merge to `main`: **lint → dry run → publish
→ verify**, in a protected environment that holds the only publish credential. It does nothing until you set the
`POLYTRANSIT_REGISTRY_URL` variable and the `POLYTRANSIT_REGISTRY_TOKEN` secret.

## 5. Verify before deploying

```bash
polytransit-contracts verify
# ok   orders.order-submitted:1.0  [verified]  (orders/order-submitted/1.0.json)
#        hash sha256:...
```

`verify` fails (`missing` or `mismatch`) unless every file is registered with identical content. The `hash` is a SHA-256 over a canonical
form of the schema (keys sorted, no insignificant whitespace), so the same schema gives the same hash whatever its formatting. A dry run
returns the hash the registry would store, and `publish` and `GET /contracts/{name}/{version}` return the one it holds, so a pipeline can
record it or compare it with an earlier run.

## 6. Deploy, then publish messages

The deploy job `needs` the publish job, so no service starts before its contracts exist. A service declares the types it publishes and
consumes; at startup it fetches those exact identities and fails (not ready) if any is missing, invalid or unreachable. The message is
named in the error, with what to do:

```
Required contract was not found.   Contract: orders.never-registered:1.0
Detail: It is not registered. Applications never create contracts: publish it first (polytransit-contracts publish), ...
```

## The registration API

| Request | Result |
| --- | --- |
| `POST /contracts` new content | `201` with the contract, its `hash` and a `Location` header |
| `POST /contracts` identical content already registered | `200`, same `hash` (idempotent; key order and whitespace do not matter) |
| `POST /contracts` different content for an existing version | `409`; the registered content is unchanged |
| `POST /contracts` incompatible with the previous version (when enforced) | `409` with `"code": "incompatible-contract"` and a `compatibility` report; nothing stored |
| `POST /contracts` malformed (identity, `schemaType`/`schemaVersion`, not JSON Schema) | `400` validation problem: `errors.contract` lists every reason |
| `POST /contracts` without a valid token | `401` with `WWW-Authenticate: Bearer` |
| `POST /contracts` token without `contracts:publish` or without the contract's namespace | `403` with `"code": "forbidden"` |
| `POST /contracts?dryRun=true` | The same validation, immutability and compatibility rules and the same errors, but `200 {dryRun, outcome: created\|alreadyRegistered, hash}` instead of `201`, and **nothing is stored** |

Registration is serialized: schema, identity, immutability and compatibility are all decided under one lock and stored in one write, so
a concurrent registration can never slip in an incompatible or conflicting version.

## Credentials and namespace ownership

| Identity | Holds | Used for |
| --- | --- | --- |
| Registration pipeline | `contracts:publish` (+ `contracts:read`) for the namespaces it owns, as a CI secret | `publish`, `verify` |
| A service | `contracts:read` for the namespaces it uses | loading its contracts at startup |
| Operators | `contracts:manage` | everything, everywhere; keep it out of pipelines |

A token that may publish to `orders` cannot register or dry-run `payments.*`. A service token can never publish. Details and the decision
table: [registry security](https://github.com/tomlazelle/PolyTransitProject/blob/main/docs/registry-security.md).

## Local development: seeding

For a laptop or the Compose demo, the registry can load a folder at startup (`Seeding:Directory`, set in `docker-compose.yml`). It is a
**development bootstrap**: it is local to the registry process, skips token checks and is not a publication workflow. For anything shared,
use the pipeline above and leave seeding off.

## Pub/sub without a contract

Validation needs a contract in the registry. An application may still publish and consume **without one**, but only by asking for it per
contract (.NET `AllowUnvalidated<T>()`, Python `validate=False`, TypeScript `{ validate: false }`, Go `polytransit.Unvalidated()`). Then:

* nothing is fetched from the registry and **no message is validated**, on publish or receipt (the payload must still be valid JSON in
  the standard envelope);
* the registry URL is optional when every contract is declared this way;
* a startup warning names each such contract;
* the wire format is unchanged, so a validated application can consume what an unvalidated one publishes, and checks it on receipt.

Without the opt-in a declared contract must be registered, and startup fails if it is not. A contract declared both ways in one
application is validated. Unvalidated contracts cannot use accepted versions or contract refresh (there is no registry version).

## What this does not do

No graphical registry or approval UI, no contract deletion or mutation, no generating contracts from types at startup, no automatic
registration by clients, no per-message registry calls.
