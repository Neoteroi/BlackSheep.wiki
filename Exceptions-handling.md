BlackSheep implements a strategy for exception handling.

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