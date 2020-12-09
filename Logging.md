Logging in BlackSheep is completely disabled by default and there are no hidden "fees" during code execution, that would be caused by no-op logging calls.

BlackSheep implements a basic integration with the built-in `logging` module, described below. Custom logging should be implemented using [middlewares](https://github.com/RobertoPrevato/BlackSheep/wiki/Middlewares), for example to integrate with services such as [Datadog](https://www.datadoghq.com) or [Azure Application Insights](https://docs.microsoft.com/en-us/azure/application-insights/app-insights-overview).

## Basic files logging
The framework implements an integration with built-in `logging` module, for basic and simple logging to files, meant for development and debugging purposes:
1. logs are organized in folders by application start date stamp (YYYYMMDD)
1. log files are organized by application start timestamp (hhmmss) and process id: when using multi-processing, each process writes to its own file (see `Recommendations` below).

For production applications, it is recommended to use a more advanced solution, for example to integrate with services such as [Datadog](https://www.datadoghq.com) or [Azure Application Insights](https://docs.microsoft.com/en-us/azure/application-insights/app-insights-overview).

## Using logging to files

In this example, logging is enabled for accesses and application messages: logging happens on console and on rotating files on the file system.
```python
import logging
from blacksheep import HttpResponse, TextContent
from blacksheep.server import Application


logging.basicConfig(level=logging.DEBUG,
                    format='%(levelname)s %(message)s - %(asctime)s')

app = Application()

app.use_sync_logging()  # <-- activates logging to files


@app.route('/')
async def home(request):
    return HttpResponse(200, content=TextContent(f'Hello, World! {datetime.utcnow().isoformat()}'))


app.start()
```

## Recommendations
The author created a library to work with async-friendly logging destinations (databases, external apis, etc.); and also a library to integrate with Azure Application Insights from applications using `asyncio`. It is recommended to use async-friendly ways to log, and a system like Application Insights to collect telemetries from web applications.

* [rolog](https://github.com/RobertoPrevato/rolog)
* [asynapplicationinsights](https://github.com/RobertoPrevato/asynapplicationinsights)