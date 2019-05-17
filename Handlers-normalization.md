Handlers normalization in `BlackSheep` framework refers to the set of features that facilitate the definition of request handlers, to offer a better experience to programmers and enable faster development.

A normal request handler is defined as an `async` function, having as input a `blacksheep.Request` object and returning an instance of `blacksheep.Response`.

```python
@app.route('/home')
async def home(request: Request) -> Response:
    pass
```

However, request handlers can be defined with different signatures, depending on their expected parameters, and they are normalized at application startup. Parameters defined in request handlers are injected automatically, see [`Model Binding`](https://github.com/RobertoPrevato/BlackSheep/wiki/Model-binding).

### Without any input
```python
@app.route('/home')
async def home():
    return text(f'Hello, World! {datetime.utcnow().isoformat()}')
```

### Synchronous functions

Synchronous functions, without `async` and `await` syntax. They are automatically wrapped in a `async` function, since the framework expects these.
```python
@app.route('/foo')
def foo_message(request):
    # return a Response
    pass
```

### With parameters
See [`Model Binding`](https://github.com/RobertoPrevato/BlackSheep/wiki/Model-binding).

## Dependency Injection
Handlers normalization is also related to built-in support for [dependency injection](https://github.com/RobertoPrevato/BlackSheep/wiki/Dependency-injection).

