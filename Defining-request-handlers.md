`BlackSheep` provides two ways to handle request handlers: using functions, and class methods.

## Request handlers as functions
Request handlers can be defined as functions, decorated to be associated with a route:

```python
from datetime import datetime
from blacksheep.server import Application
from blacksheep.server.responses import text


app = Application()

@app.route('/')
async def home(request):
    return text(f'Hello, World! {datetime.utcnow().isoformat()}')


@app.route('/foo')
async def foo(request):
    return text('foo')
```

## Request handlers as class methods
Request handlers can also be defined as class methods, using classes that inherit the `blacksheep.server.controllers.Controller` class (name taken from MVC architecture), and define routes using a router's methods.

```python
from datetime import datetime
from blacksheep.server import Application
from blacksheep.server.responses import text
from blacksheep.server.controllers import Controller, get


app = Application()


class Home(Controller):

    def greet(self):
        return 'Hello World'

    @get('/')
    async def index(self, request: Request):
        assert isinstance(self, Home)
        return text(self.greet())

    @get('/foo')
    async def foo(self):
        assert isinstance(self, Home)
        return text('foo')
```
Using controllers has the following benefits:
* Controllers support dependency injection to receive services for their constructors, in addition to dependency injection for every single request handler
* Controllers support defining an `on_request(request: Request)` method, that gets called at every single web request, `on_response(response: Response)` method, and base `route` (defined as class method) for all handlers defined in the class.

They can therefore help avoiding code repetition, in some circumstances.

The following example shows how dependency injection can be used for controllers' constructors, and an implementation of `on_request` method:
```py

app = Application()


class Settings:

    def __init__(self, greetings: str):
        self.greetings = greetings


class Home(Controller):

    def __init__(self, settings: Settings):
        self.settings = settings  # NB: controllers are instantiated dynamically at every web request

    async def on_request(self, request: Request):
        print('[*] Received a request!!')

    def greet(self):
        return self.settings.greetings

    @get('/')
    async def index(self, request: Request):
        return text(self.greet())

# NB:
app.services.add_instance(Settings(value))
```

If route methods (e.g. `head`, `get`, `post`, `put`, `patch`) from `blacksheep.server.controllers` are used, then the default singleton `Router` instance for controllers is used. It is also possible to use a specific router, as long as this router is bound to the application object:

```py
app = Application()
app.controllers_router = Router()
get = app.controllers_router.get
```
