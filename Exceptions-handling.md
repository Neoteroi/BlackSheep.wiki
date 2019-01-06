BlackSheep implements a strategy for exception handling. Every `Application` object has a `exception_handlers` dictionary (`dict` type), that can be configured with `int` and `type` keys, and exception handlers values. Exceptions inheriting from `HttpException` type are mapped to handlers by their status code, using the `int` keys. While user defined exceptions are mapped to handlers by their type.

An exception handler is defined as a function with the following signature:
```python
# where Request and Response are classes from blacksheep

async def exception_handler(self, request: Request, exc: Exception) -> Response:
    pass
```

Example:
```python

class CustomException(Exception):
    pass

async def exception_handler(self, request, exc: CustomException):
    nonlocal app
    assert self is app
    assert isinstance(exc, CustomException)
    return Response(200, content=TextContent('Called'))

app.exceptions_handlers[CustomException] = exception_handler

@app.router.get(b'/')
async def home(request):
    # of course, the exception can be risen at any point (in your business logic layer; for example)
    raise CustomException()

```