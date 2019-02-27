The HTTP Client implemented in BlackSheep supports middlewares. HTTP Server/Client frameworks usually implement middlewares only on the server part. But if a design pattern is good, why not implementing it on the client, too?

Middlewares on the server are functions that are executed in order, at every request-response cycle, and enable manipulation of incoming requests and outgoing responses. Middlewares support interruption of the chain: that is, returning an HTTP response without firing all handlers in the chain, for example to return HTTP 401 Unauthorized when applying an authentication strategy. The HTTP client can benefit from the same design pattern, and this is supported in BlackSheep.

## Client middleware example

```python
async def client_example_middleware(request, next_handler):

    # do something before the request is sent
    response = await next_handler(request)

    # do something with the response from remote server
    return response

client = ClientSession()
client.middlewares.append(client_example_middleware)
client.configure()
```