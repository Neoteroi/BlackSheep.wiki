Handlers normalization in `BlackSheep` framework, refers to the set of features that facilitate the definition of request handlers, to offer a better experience to programmers and enable faster development.

A normal request handler is defined as an `async` function, having as input a `blacksheep.Request` object and returning an instance of `blacksheep.Response`.

```python
@app.route('/home')
async def home(request: Request) -> Response:
    pass
```

However, request handlers can be defined with different signatures, depending on their expected parameters, and they are normalized at application startup.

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

### Route parameters

Route parameters can be bound automatically and injected to request handlers defined by the users of the framework, by matching name. No need to remember how to read the route values from the request object!

```python
@app.route('/echo/:message')
def echo(message):
    return text(message)
```

```python
@app.route('/something/:message/:another_message')
async def example(message, another_message):
    pass
```

### Query string parameters
Exactly like route parameters, query string parameters can be injected to request handlers when applicable, by matching name.
```python
@app.route('/with-query')
async def with_query(request: Request, search: str):
    pass
```

**Instead of:**
```python
@app.route('/with-query')
async def with_query(request: Request):
    search = request.query.get('search')
    if not search:
        return BadRequest('missing search')
```

### Type hinting and automatic parsing of parameters
For both route bound parameters and query string parameters, BlackSheep framework parses automatically symple types (`int, float, bool`) and `List[]` objects. Query string parameters also support lists of values.

```python
from typing import List

@app.route('/with-query')
async def with_query(request: Request, x: List[str], y: int):
    # the function is called when `y` can be parsed as integer; 
    # BadRequest is returned otherwise
    # and x must be present, 
    # example:   /with-query?x=foo&x=ufo&y=20
    pass
```

Optional parameters are handled properly:
```python
from typing import Optional

@app.route('/with-query')
async def with_query(request: Request, y: Optional[int]):
    # the function is called when `y` is None, or can be parsed as integer; 
    # BadRequest is returned otherwise
    # example:   /with-query  is valid
    # example:   /with-query?y=20  is valid
    # example:   /with-query?y=foo  is not valid; BadRequest response is returned with a descriptive message
    pass
```

```python
from typing import List, Optional

@app.route('/with-query')
async def with_query(request: Request, y: Optional[List[int]]):
    # the function is called when `y` is None, or can be parsed as list of integers; 
    # BadRequest is returned otherwise
    # example:   /with-query  is valid
    # example:   /with-query?y=20  is valid  -> function is called with [20]
    # example:   /with-query?y=20&y=12  is valid  -> function is called with [20, 12]
    # example:   /with-query  is valid  -> function is called with None
    # example:   /with-query?y=foo  is not valid; BadRequest response is returned with a descriptive message
    pass
```

## Dependency Injection
Handlers normalization is also related to built-in support for [dependency injection](https://github.com/RobertoPrevato/BlackSheep/wiki/Dependency-injection).

