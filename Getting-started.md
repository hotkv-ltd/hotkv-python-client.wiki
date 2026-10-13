This page repeats the install and first-use steps from the [README](https://github.com/hotkv-ltd/hotkv-python-client#readme). The README is the full guide and is always the most current.

## Install

```bash
pip install hotkv-client
```

The package is called `hotkv-client` on PyPI and imported as `hotkv`.

Requires Python 3.9 or later. The LangChain, LlamaIndex and LiteLLM
integrations (see the README) need Python 3.10 or later, which those libraries
require; the rest of the client runs on 3.9.

## Quick start

```python
import hotkv

client = hotkv.HotKV(host="localhost", port=6379)
client.set("greeting", "hello")
print(client.get("greeting"))  # b"hello"
client.close()
```

Or build a client from a connection string:

```python
client = hotkv.from_url("hotkv://user:password@localhost:6379/0")
```

`hotkv.from_url()` and `HotKV(...)` accept `hotkv://`, `hotkvs://` (TLS),
and, for drop-in migration, `redis://`/`rediss://`; `unix:///path/to.sock`
addresses a Unix domain socket.

### Asyncio

```python
import asyncio
import hotkv.asyncio

async def main():
    client = hotkv.asyncio.HotKV(host="localhost", port=6379)
    await client.set("greeting", "hello")
    print(await client.get("greeting"))
    await client.close()

asyncio.run(main())
```

The asyncio client mirrors the sync one method for method. One important
difference: because its `execute_command()` is a coroutine function, every
call on an asyncio pipeline must be awaited too, even while queuing (see Pipelines in the README).
