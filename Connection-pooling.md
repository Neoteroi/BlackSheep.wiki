The HTTP client in BlackSheep implements connection pooling. Meaning that connections to the same host and port are kept in memory and reused for different request-response cycles, when applicable. By default, connections are not disposed as long as they are kept open.

Implementation: [/blacksheep/client/pool.py](https://github.com/RobertoPrevato/BlackSheep/blob/master/blacksheep/client/pool.py).

Connections are created using `asyncio` function `loop.create_connection`.

## Important notice
To benefit from connection pooling, instantiate HTTP clients responsibly. The client implemented in BlackSheep doesn't use any global object, to reuse the same pool across different instances of the `ClientSession` class.

It is recommended to instantiate a single instance of HTTP client and to register it as service of the application:

```python

async def configure_http_client(app):
    http_client = ClientSession()
    # configure client middlewares as desired (...)
    http_client.configure()
    app.services['http_client'] = http_client

app.on_start += configure_http_client

async def dispose_http_client(app):
    http_client = app.services.get('http_client')
    await http_client.close()

app.on_stop += dispose_http_client

```

When following this approach, the http client can be automatically injected to request handlers like in this example:
```python
# Note: html below is --> 
#    from blacksheep.server.responses import html

@app.route('/proxy')
async def get_something(http_client):
    response = await http_client.get('https://docs.python.org/3/')

    assert response is not None
    data = await response.text()
    return html(data)
```

Otherwise, instantiate a single connection pool and use it across several instances of HTTP clients:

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
