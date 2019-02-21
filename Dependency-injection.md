BlackSheep supports built-in dependency injection for request handlers. The `application` object exposes a `services` property, which is bound to every handled request.

When a request handler defines a parameter whose name, or type annotation, can be found in the `services` object of the application at start up time, this service is automatically injected to the function call of the request handler.

## Example
For example, your application can define an abstract class for `CatRepository`, and a concrete implementation for automated tests `InMemoryCatRepository` and a real one for your application `PostgresCatRepository`.

When configuring the application for your automated tests, you want to register a service using the mock cat repository:

```python
app.services[CatRepository] = InMemoryCatRepository()
```

When configuring the application for your real run, you want to register the repository that uses Postgres:

```python
app.services[CatRepository] = PostgresCatRepository()  # adjust constructor as needed
```

### Automatic binding

When defining request handlers, services are automatically injected by the framework, if function arguments match the content of `app.services` by name or type annotation:

```python
@app.route('/:cat_id')
async def get_cat(cat_id: str, repo: CatRepository):
    return await repo.get_cat(cat_id)
```

Dependency injection improves the architecture, simplifies testing, and reduces the amount of code that must be typed.

### Services that require asynchronous initialization
Services that require asynchronous initialization can be configured inside `app_start` callbacks, like in the following example:

```python
class Example:

    def __init__(self, text):
        self.text = text


async def configure_something(app):
    await asyncio.sleep(0.5)  # simulate 500 ms delay

    # configure a service (this will be automatically injected in request handlers)
    app.services[Example] = Example('Hello World')


app.on_start += configure_something


@app.route('/')
async def home(service: Example):
    return text(f'{service.text}! {datetime.utcnow().isoformat()}')
```

Services configured this way are automatically injected in request handlers, when a parameter name or type annotation matches a key inside `app.services`. Services that require disposing should be disposed in `on_stop` callback.

```python
async def dispose_example(app):
    service = app.services[Example]
    await service.dispose()

app.on_stop += dispose_example
```

---

By default the `services` object is a simple dictionary, but it can be replaced by any object implementing a `get(item)` method. This is to not add an additional dependency to `BlackSheep` framework. It is recommended to adopt a solution for dependency injection, like [rodi](https://github.com/RobertoPrevato/rodi), which is a library from the same author of BlackSheep framework.

The injection of services is a part of the feature documented as [`Handlers normalization`](https://github.com/RobertoPrevato/BlackSheep/wiki/Handlers-normalization).
