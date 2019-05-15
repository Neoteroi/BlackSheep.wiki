BlackSheep implements integration with [Jinja2 templating engine](http://jinja.pocoo.org/docs/2.10/). This dependency is optional, therefore it requires separate installation.

```bash
pip install Jinja2
```

## Configuration
This example shows how to use Jinja2 templating engine with BlackSheep:
```python
from jinja2 import PackageLoader
from blacksheep.server import Application
from blacksheep.server.templating import use_templates

app = Application()

# NB: this example requires a package called 'app'; 
# containing a 'templates' folder (regular Jinja2 setup)
view = use_templates(app, loader=PackageLoader('app', 'templates'))

# view is a function that returns rendered HTML views; it can be used this way:

@app.route('/')
async def home(request):
    return view('home', {
        'example': 'Hello',
        'foo': 'World'
    })

app.start()
```

Expected folder structure for this example:
```
⬑ app
     ⬑ template
          home.html   <-- template file loaded by `view` function
     __init__.py

example.py <-- file containing server definition
```

If the `use_templates` function is called more than once, the Jinja2 environment is configured only once, but new `view` functions are returned. It is recommended to keep this setup in a single file, and import the `view` function in files that define routes for the application.

## Async mode
It is possible to enable Jinja2 [async mode](http://jinja.pocoo.org/docs/2.10/api/#async-support), using the parameter `enable_async`:

```python
view = use_templates(app, loader=PackageLoader('tests.testapp', 'templates'), enable_async=enable_async)
```

When `enable_async` is true, the function returned by `use_templates` is asynchronous, otherwise it is synchronous.

```python
    @app.router.get(b'/')
    async def home():
        return await view('home', title='Example')
```

## Loading templates
It is possible to load templates by name including '.html', or without file extension; '.html' extension is added automatically. Extension must be lower case.

```python
@app.route('/')
async def home(request):
    return view('home.html', {
        'example': 'Hello',
        'foo': 'World'
    })

# or...

@app.route('/')
async def home(request):
    return view('home', {
        'example': 'Hello',
        'foo': 'World'
    })
```