The HTTP client in BlackSheep implements connection pooling. Meaning that connections to the same host and port are kept in memory and reused for different request-response cycles, when possible. By default, connections are not disposed as long as they are kept open.

Implementation: [/blacksheep/client/pool.py](https://github.com/RobertoPrevato/BlackSheep/blob/master/blacksheep/client/pool.py).

Connections are created using `asyncio` function `loop.create_connection`.

## Considerations about `ClientSession` class
To make the client more user-friendly, default connection pools are reused by loop id. This is to prevent users from killing the performance of their applications simply by instantiating many times `ClientSession` (for example, at every web request).

However, it is recommended to instantiate a single instance of HTTP client and register it as service of the application:

```python

async def configure_http_client(app):
    http_client = ClientSession()

    http_client.configure()
    app.services.add_instance(http_client)  # register a singleton

app.on_start += configure_http_client

async def dispose_http_client(app):
    http_client = app.services.get(ClientSession)  # obtain the http client
    await http_client.close()

app.on_stop += dispose_http_client

```

When following this approach, the http client can be automatically injected to request handlers, and services that need it, like in this example:
```python
from blacksheep.server.responses import html


@app.route('/get-python-homepage')
async def get_python_homepage(http_client):
    response = await http_client.get('https://docs.python.org/3/')

    assert response is not None
    data = await response.text()
    return html(data)
```

Otherwise, instantiate a single connection pools and use it across several instances of HTTP clients:

```python
from blacksheep.client import ClientSession
from blacksheep.client.pool import ClientConnectionPools

# instantiate a single instance of pools
pools = ClientConnectionPools(loop)  # loop is an asyncio loop

# instantiate clients using the same pools
client_one = ClientSession(pools=pools)

client_two = ClientSession(pools=pools)

client_three = ClientSession(pools=pools)
```
