# Python quickstart

Python 3.11+. From the repository root: `pip install -e python`. Prerequisite: the broker and registry from the
[quickstart overview](Quickstart).

Python works with the contract's JSON directly, so **defining the message is declaring which contract you use**; the
schema comes from the registry at startup.

## Publish

```python
import asyncio
import uuid
from datetime import datetime, timezone
from polytransit import Messaging

async def main():
    m = Messaging("order-producer", registry_url="http://localhost:5050", amqp_url="amqp://guest:guest@localhost:5672/")
    m.publishes("orders.order-submitted:1.0")            # declare the contract (name:version)

    async with m:                                         # fetch contracts, connect, declare topology
        await m.publish("orders.order-submitted", {
            "orderId": str(uuid.uuid4()),
            "total": 125.50,
            "submittedAt": datetime.now(timezone.utc).isoformat(),
        })                                                # returns once the broker confirmed it

asyncio.run(main())
```

A payload that breaks the contract (for example `"total": -5`) raises before anything is sent.

## Consume

```python
import asyncio
from polytransit import Messaging

async def on_order(ctx):                                  # only validated messages arrive here
    print("order", ctx.payload["orderId"], "total", ctx.payload["total"], "from", ctx.source)
    # raise an exception to have the message retried, then moved to the error queue

async def main():
    m = Messaging("order-consumer", registry_url="http://localhost:5050", amqp_url="amqp://guest:guest@localhost:5672/")
    m.consumes("orders.order-submitted:1.0", on_order)
    async with m:
        await asyncio.Event().wait()                      # run until cancelled

asyncio.run(main())
```

**Without a registered contract.** Validation needs a registered contract. To publish or consume without one, opt out per contract
(explicit; a warning is logged at startup, and `registry_url` becomes optional):

```python
m = Messaging("scratch", amqp_url="amqp://guest:guest@localhost:5672/")
m.publishes("scratch.note:1.0", validate=False)
m.consumes("scratch.note:1.0", handler, validate=False)
```

Run the consumer first, then the producer. More options (retry, idempotency inbox, health): [python/README.md](https://github.com/tomlazelle/PolyTransitProject/blob/main/python/README.md).
