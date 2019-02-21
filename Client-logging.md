BlackSheep implements a basic integration with the built-in `logging` module, described below. Custom logging should be implemented using [middlewares](https://github.com/RobertoPrevato/BlackSheep/wiki/Middlewares), for example to integrate with services such as [Datadog](https://www.datadoghq.com) or [Azure Application Insights](https://docs.microsoft.com/en-us/azure/application-insights/app-insights-overview).

## Basic files logging
Following example shows how to enable logging for an HTTP client.

```python
import asyncio
from blacksheep.client import ClientSession


async def client_example(loop):
    async with ClientSession() as client:
        client.use_sync_logging()
        
        for i in range(5):
            response = await client.get('https://docs.python.org/3/')

            assert response is not None
            text = await response.text()
            print(f'{i} OK!')

            await asyncio.sleep(0.5)


loop = asyncio.get_event_loop()
loop.run_until_complete(client_example(loop))
```