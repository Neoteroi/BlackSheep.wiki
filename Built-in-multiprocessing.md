Since BlackSheep framework is targeting `CPython`, and when using CPython multi-threading doesn't help a single process with many threads using each their own event loop (this happens in `Kestrel`, the new framework from Microsoft), due to `GIL`; it features built-in support for multi processing. By default, BlackSheep spawns one process for each CPU core available on the host, all listening to the same port. This is why BlackSheep targets mainly `Linux`: the kernel is used as load balancer for several processes responding to requests on the same port.

## Configuration
To configure the number of processes, use the `ServerOptions` class:

```python
from blacksheep.server import Application, ServerOptions

app = Application(options=ServerOptions(host='', port=8000, processes_count=1))
```