Since BlackSheep framework is targeting `CPython`, and when using CPython, multi-threading doesn't help to increase the efficiency of `asyncio` applications using even loops † (due to `GIL`); it features built-in support for multi processing. By default, BlackSheep spawns one single process, but it's possible to configure it to spawn several processes, all listening to the same port. This is why BlackSheep targets mainly `Linux`: the kernel is used as load balancer for several processes responding to requests on the same port.

> **†** This happens in Kestrel, the latest implementation of HTTP server from Microsoft. In Kestrel, multi-threading is used to spawn many threads, each with its own event loop. This is important because CPU intensive operations block an event loop. Kestrel internally uses `libuv`: the same C networking library for event loops used in Node.js and wrapped by `uvloop` (Python wrapper for `asyncio`).

## Configuration
To configure the number of processes, use the `ServerOptions` class, in this example one process, and therefore one instance of the application, is created for each available CPU in the host:

```python
from multiprocessing import cpu_count
from blacksheep.server import Application, ServerOptions

app = Application(options=ServerOptions(host='', port=8000, processes_count=cpu_count()))
```