BlackSheep implements "Model Binding", a feature inspired by [ASP.NET web framework](https://docs.microsoft.com/en-us/aspnet/core/mvc/models/model-binding?view=aspnetcore-2.2), consisting in automatic binding and parsing of request parameters. This improves code quality and developer's experience, since it provides a strategy to read values from request objects, and removes the need to write inside request handlers parts that read values from query string, body, headers, etc.
Request handlers are normalized at application startup, and depending on their signatures, binder classes that extract parameters from requests are configured. Binding can be implicit, or explicit when the programmer specifies exact binders from `blacksheep.server.bindings`.

> **Note:** In this documentation, the terms "Value Binding" and "value binders" are also used.

## Explicit binding
Value binders can be defined explicitly, using type hints and classes from `blacksheep.server.bindings`.

**Example:**
```python
from blacksheep.server.bindings import (FromJson,
                                        FromHeader,
                                        FromQuery,
                                        FromRoute,
                                        FromServices)

@app.router.put(b'/:d')
async def example(a: FromQuery(List[str]),
                  b: FromServices(Dog),
                  c: FromJson(Cat),
                  d: FromRoute(),
                  e: FromHeader(name='X-Example')):
    pass
```
In this case, the request handler for HTTP PUT on `/:d/` route, will get called after extracting parameters from the request object:
* a list of strings from the query string, from a parameter with name 'a'
* a service of type `Dog`, from configured `application.services` (Dependency Injection)
* a request body JSON payload, of type `Cat`
* a string, from `d` route value
* a string, from `X-Example` request header

If input parameters cannot be extracted, a `BadRequest` exception is raised and the client receives HTTP 400 explaining the cause of the problem.

## Custom binders
It is possible to define custom binders, subclassing from `Binder`, `SyncBinder`, and other classes from `bindings` module.

### Optional parameters
To define optional parameters, there are two options:
1. using `typing.Optional` hint
1. specifying `required=False` when configuring explicit binders

```python
@app.router.get(b'/')
async def example(a: FromQuery(List[str] required=False):
    pass
```

Or,
```python
@app.router.get(b'/')
async def example(a: FromQuery(Optional[List[str]]):
    pass
```

## Implicit binding
Implicit binding happen when:
1. a request handler has a signature with parameters different than `request`
1. parameters are not annotated with types, or are annotated with type hints that are not instances of `Binder` class

An example of implicit binding is as follows: in the request handler below, `culture_code` and `area` are read from request route values, because the route contains parameters with matching name.

```python
@app.router.get(b'/:culture_code/:area')
async def home(request, culture_code, area):
    return text(f'Request for: {culture_code} {area}')
```
In this case, configured binders are of type `FromRoute`.

Implicit bindings happen with this priority:
1. If the route contains a parameter with matching name, a `FromRoute` binder is configured.
1. If a service is configured inside app.services, matching by name or type hint, a `FromServices` is configured.
1. If the parameter type hint is not configured, or is configured as a type that suits query string parameters (`str, int, float, bool, List, List/Sequence/Tuple[str/int/float/bool]`) then a `FromQuery` parameter is configured. By default a list of strings is injected when the request handler is called.
1. If the parameter has a type hint different than simple types listed above, then a `FromJson` binder is configured.

Explicit and implicit binding can be mixed freely, so this is a valid example:

```python
@app.router.post(b'/:culture_code')
async def home(request, culture_code, item: FromJson(Item)):
    # culture_code comes from route (is a str)
    # item is an instance of Item class, parsed from JSON input
    return text(f'Request for: {culture_code}')
```
