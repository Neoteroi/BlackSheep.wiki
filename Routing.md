BlackSheep framework implements routing, as a way to register handlers for different request paths.

Examples
```python
from blacksheep.server import Application
from blacksheep.server.bindings import FromJson
from blacksheep import HttpResponse, TextContent


app = Application()


@app.router.get('/api/item/:item_id')
async def get_item_by_id(request):
    item_id = request.route_values.get('item_id')
    # continue...


class Item:
    ...


@app.router.post('/api/item')
async def create_item(request, item: FromJson(Item)):
    ...


@app.router.delete('/api/item/:item_id')
async def delete_item(request, item_id ):
    ...


app.start()
```

Another option is to use the `app.route` function:
```python
@app.route('/ufo')
async def ufo(request):
    # handle request...


@app.route('/foo', methods=['GET', 'HEAD'])
async def foo(request):
    # handle request...
```

Yet another option, alternative to decorators, is as follows:

```python
from blacksheep.server import Application
from blacksheep.entities import HttpResponse, TextContent


app = Application()


async def get_item_by_id(request):
    item_id = request.route_values.get('item_id')
    # continue...


async def create_item(request):
    data = await request.json()
    # continue...


async def delete_item_by_id(request):
    item_id = request.route_values.get('item_id')
    # continue...


app.router.add_get('/api/item/:item_id', get_item_by_id)
app.router.add_post('/api/item', create_item)
app.router.add_delete('/api/item/:item_id', delete_item_by_id)


app.start()
```

## Note on caching
The `Router` should not be modified after application startup: calls to `get_match` with same method and path parameters are cached using `functools.lru_cache`.

## Route parameters
Route parameters can be defined using `:` signs at the beginning of a path fragment:

```
/api/v1/users/:user_id

/api/v1/users/:user_id/account/:account_id
```

Route parameters are then accessible from the request object, through `route_values` property:

```python

@app.route('/api/v1/users/:user_id/account/:account_id')
async def get_user_account(request):
    user_id = request.route_values.get('user_id')
    account_id = request.route_values.get('account_id')
    # ...
```

### Automatic binding

Parameters are automatically bound, if the request handler signature contains parameters with matching name, for example:

```python

@app.route('/api/v1/users/:user_id/account/:account_id')
async def get_user_account(request, user_id, account_id):
    # ...
```

This can be combined with services registered in the application, refer to [Dependency injection](https://github.com/RobertoPrevato/BlackSheep/wiki/Dependency-injection).