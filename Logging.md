BlackSheep implements an integration with built-in `logging` module, for access and error logs. Logging is completely disabled by default and there are no hidden "fees" during code execution, that would be caused by no-op logging calls. Enabling this kind of logging causes the configuration of a dedicated middleware.

In this example, logging is enabled for accesses and application messages: logging happens on console and on rotating files on the file system.
```python
import logging
from blacksheep import HttpResponse, TextContent
from blacksheep.server import Application


logging.basicConfig(level=logging.DEBUG,
                    format='%(levelname)s %(message)s - %(asctime)s')

app = Application()

app.use_sync_logging()


@app.route('/')
async def home(request):
    return HttpResponse(200, content=TextContent(f'Hello, World! {datetime.utcnow().isoformat()}'))


app.start()
```

Custom logging can be achieved implementing middlewares as desired, for example to integrate with services such as [Datadog](https://www.datadoghq.com) or [Azure Application Insights](https://docs.microsoft.com/en-us/azure/application-insights/app-insights-overview).

## Recommendations
The author created a library to work with async-friendly logging destinations (databases, external apis, etc.); and also a library to integrate with Azure Application Insights from applications using `asyncio`. It is recommended to use async-friendly ways to log, and a system like Application Insights to collect telemetries from web applications.

* [rolog](github.com/RobertoPrevato/rolog)
* [asynapplicationinsights](github.com/RobertoPrevato/asynapplicationinsights)