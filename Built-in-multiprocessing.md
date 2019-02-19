BlackSheep features built-in support for multi processing. When multi-processing is enabled, the framework forks several processes, each having an identical copy of the `Application` object, handling web requests in the same way and listening on the same port. By default, a single instance of the application is started in the same process started by the user. This is why BlackSheep targets mainly `Linux`: the kernel is used as load balancer for several processes responding to requests on the same port.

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
