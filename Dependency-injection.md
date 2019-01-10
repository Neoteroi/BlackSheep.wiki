BlackSheep supports built-in dependency injection for request handlers. The `application` object exposes a `services` property, which is bound to every handled request.

When a request handler defines a parameter whose name, or type annotation, can be found in the `services` object of the application at start up time, this service is automatically injected to the function call of the request handler.

## Example
For example, your application can define an abstract class for `abc.CatRepository`, and a concrete implementation for automated tests `inmemory.InMemoryCatRepository` and a real one for your application `postgres.PostgresCatRepository`.

When configuring the application for your automated tests, you want to register a service using the mock cat repository:

```python
app.services[CatRepository] = InMemoryCatRepository()
```

When configuring the application for your real run, you want to register the real repository using Postgres:

```python
app.services[CatRepository] = PostgresCatRepository()  # adjust constructor as needed
```

When defining request handlers, services can be automatically injected by the framework, if function arguments match the content of `app.services` by name or type annotation:

```python
@app.route('/:cat_id')
async def get_cat(cat_id: str, repo: CatRepository):
    return await repo.get_cat(cat_id)
```

Dependency injection improves the architecture, it simplifies testing, and reduces the amount of code that must be typed.
---

By default the `services` object is a simple dictionary, but it can be replaced by any object implementing a `get(item)` method. This is to not add an additional dependency to `BlackSheep` framework. It is recommended to adopt a solution for dependency injection, like [rodi](https://github.com/RobertoPrevato/rodi), which is a library from the same author of BlackSheep framework.

The injection of services is a part of the feature documented as [`Handlers normalization`](https://github.com/RobertoPrevato/BlackSheep/wiki/Handlers-normalization).
