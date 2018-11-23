# Middlewares
BlackSheep supports middlewares, providing a flexible way to define chains of functions to handle requests. A possible example is to define middlewares that implement authentication and authorization logic. When configured, middlewares are applied to every web request. 

> **Note:** When a function should be called only for certain routes, use instead a wrapper function.

Middlewares are called in order: each receives the `HttpRequest` object as first parameter, and the next handler to be called as second parameter. Any middleware can decide to not call the next handler, and return an `HttpResponse`. For example, if an authentication middleware determines that the request is not authenticated, its middleware would return an HttpResponse with status 401 without calling the next handler.

Configuring middlewares is straightforward:

```python
from blacksheep.server import Application
from blacksheep.entities import HttpResponse, TextContent


app = Application()


async def middleware_one(request, handler):
    print('middleware one: A')
    response = await handler(request)
    print('middleware one: B')
    return response


async def middleware_two(request, handler):
    print('middleware two: C')
    response = await handler(request)
    print('middleware two: D')
    return response


@app.router.get('/')
async def home(request):
    print('hello!')
    return HttpResponse(200, content=TextContent('Hello, World!'))


app.middlewares.append(middleware_one)
app.middlewares.append(middleware_two)

app.start()
```

In this example, the following data would be printed to console:
```
middleware one: A
middleware two: C
'hello!'
middleware two: D
middleware one: B
```

## Resolution chains
When middlewares are defined for an application, resolution chains are built at its start. Every handler configured in the application router is replaced by a chain, executing middlewares in order down to the registered handler.

## Use of middlewares for logging
BlackSheep framework relies on middlewares to abstract collateral logic from the __core__ responsibility of the web framework. By "core responsibility" it is intended processing of HTTP requests and responses, according to standards. An example of collateral logic is logging function calls and exceptions. The provided method to enable access and errors log is implemented as a middleware, therefore when logging is disabled the overhead of logging calls is totally removed.