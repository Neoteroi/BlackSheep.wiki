BlackSheep implements automatic generation of OpenAPI Documentation for most
common scenarios, and provides methods to enrich the documentation with details.
More complex scenarios can be expressed through manual configuration. This
project template includes an example of OpenAPI Documentation, and exposes
a Swagger UI to inspect the API at `/docs` path.

See the source code of the [`BlackSheep-MVC` project template](https://github.com/RobertoPrevato/BlackSheepMVC), to see how documentation is organized and configured (`app.docs`, `app.controllers.docs`).

After running the application using, navigate to its `/docs` path to see the
documentation:

![OpenAPI Docs](https://labeuwstacc.blob.core.windows.net/posts/openapi-docs.png)

## Example

```python
import uvicorn
from openapidocs.v3 import Info

from blacksheep.server import Application
from blacksheep.server.openapi.v3 import OpenAPIHandler
from blacksheep.server.responses import text

app = Application()

docs = OpenAPIHandler(info=Info(title="Example", version="0.0.1"))
docs.bind_app(app)


@docs(tags=["Greetings"], responses={200: "Returns Hello!"})
@app.route("/hello")
async def hello(request):
    """
    Used to express a greeting, answer a telephone, or attract attention.
    """
    return text(f"Hello!")


@docs(tags=["Greetings"], responses={200: "Returns Good evening!"})
@app.route("/good-evening")
async def good_evening(request):
    """
    Used to say hello to someone in the evening.
    """
    return text(f"Good evening!")
```

![OpenAPI Simple Example](https://labeuwstacc.blob.core.windows.net/posts/openapi-simple-example.png)