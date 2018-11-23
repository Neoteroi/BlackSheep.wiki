# Wrapping functions
This piece of documentation describes a pattern when coding Python asynchronous applications, and the recommended way of implementing logic such as authentication, for specific routes.

Consider the following scenario:
* certain methods are publicly accessible for anyone (anonymous users can access them)
* other methods require authentication

```python
from blacksheep.server import Application
from blacksheep.entities import HttpResponse, TextContent


app = Application()

@app.route('/')
async def home(request):
    return HttpResponse(200, content=TextContent(f'Hello, World! {datetime.utcnow().isoformat()}'))


# We want to require authentication for this handler:
@app.route('/private')
async def requires_auth(request):
    return HttpResponse(200, content=TextContent('Secret'))


# and also for this handler:
@app.route('/another_private')
async def another_requires_auth(request):
    return HttpResponse(200, content=TextContent('Secret'))


app.start()
```

The most flexible option is to define an authentication handler as a wrapper for the asynchronous handlers:

```python
from functools import wraps


def auth(self):

    def decorator(next_handler):
        @wraps(next_handler)
        async def wrapped(request):
            # Apply here your authentication logic for the request, as desired
            # a valid example is JWT Bearer authentication
            # if the user is not authorized, do not call the next handler!
            # throw exception or return a response, as you prefer
            return await next_handler(request)
        return wrapped
    return decorator
```

Then, use this decorator on your functions (**note**: the order of the decorators is important):

```python
from my_auth_module import auth

@app.route('/')
async def home(request):
    return HttpResponse(200, content=TextContent(f'Hello, World! {datetime.utcnow().isoformat()}'))


@app.route('/private')
@auth()
async def requires_auth(request):
    return HttpResponse(200, content=TextContent('Secret'))


@app.route('/another_private')
@auth()
async def another_requires_auth(request):
    return HttpResponse(200, content=TextContent('Secret'))
```

Or, using the alternative routing method:
```python
from my_auth_module import auth


async def home(request):
    return HttpResponse(200, content=TextContent(f'Hello, World! {datetime.utcnow().isoformat()}'))


@auth()
async def requires_auth(request):
    return HttpResponse(200, content=TextContent('Secret'))


@auth()
async def another_requires_auth(request):
    return HttpResponse(200, content=TextContent('Secret'))


app.router.add_get('/', home)
app.router.add_get('/private', requires_auth)
app.router.add_get('/another_private', another_requires_auth)
```
