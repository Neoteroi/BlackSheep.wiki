BlackSheep framework is targeting `CPython`, and when using CPython, multi-threading doesn't help to increase the efficiency of `asyncio` applications using even loops † (due to the `GIL`). For this reason, BlackSheep features built-in support for multi processing. When multi-processing is enabled, BlackSheep forks several processes, each having an identical copy of the `Application` object. By default, BlackSheep spawns one single process, but it's possible to configure it to use several processes, all listening to the same port. This is why BlackSheep targets mainly `Linux`: the kernel is used as load balancer for several processes responding to requests on the same port.

> **†** This happens in Kestrel, the latest implementation of HTTP server from Microsoft. In Kestrel, multi-threading is used to spawn many threads, each with its own event loop. This is important because CPU intensive operations block an event loop. Kestrel internally uses `libuv`: the same C networking library for event loops used in Node.js and wrapped by `uvloop` (Python wrapper for `asyncio`).

## Configuration
To configure the number of processes, use the `ServerOptions` class, in this example one process, and therefore one instance of the application, is created for each available CPU in the host:

```python
from multiprocessing import cpu_count
from blacksheep.server import Application, ServerOptions

app = Application(options=ServerOptions(host='', port=8000, processes_count=cpu_count()))
```

## Monitoring of processes
In BlackSheep, multi-threading is used to monitor the health of spawned processes (when stucked, processes are killed and recreated), and to monitor the connections for each instance of the `Application`, and update the current server time.

## Brother for PyPy
I am planning to release a pure Python implementation of my web framework, for [PyPy](https://pypy.org), with name `BlueSheep`.