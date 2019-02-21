The HTTP Client implemented in BlackSheep supports middlewares, considered a good design pattern enabling clean code.

Most other HTTP Server/Client frameworks implement middlewares only on the server part. But if a design pattern is good, why not implementing it on the client, too?

Middlewares on the server are functions that are executed in order, and enable manipulation of incoming requests and interruption of the chain (that is, returning an HTTP response without firing all handlers in the chain, for example to return HTTP 401 Unauthorized when applying an authentication strategy). Similarly, middlewares on the client side are chains of handlers that are applied at each web request / response cycle and enable manipulation of request and response objects.

```python
async def client_example_middleware(request, next_handler):
    response = await next_handler(request)

    return response

client = ClientSession()
client.middlewares.append(client_example_middleware)
client.configure()
```