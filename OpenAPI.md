BlackSheep implements automatic generation of OpenAPI Documentation for most
common scenarios, and provides methods to enrich the documentation with details.
More complex scenarios can be expressed through manual configuration. This
project template includes an example of OpenAPI Documentation, and exposes
a Swagger UI to inspect the API at `/docs` path.

See the source code of the [`BlackSheep-MVC` project template](https://github.com/RobertoPrevato/BlackSheepMVC), to see how documentation is organized and configured (`app.docs`, `app.controllers.docs`).

After running the application using, navigate to its `/docs` path to see the
documentation. The provided UI looks like this:

![OpenAPI Docs](https://labeuwstacc.blob.core.windows.net/posts/openapi-docs.png)

## Example
The code below shows a basic example of how the `OpenAPIHandler` class is used to provide endpoints for OpenAPI Documentation and specification files.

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

Inspections are executed only at application start, after all request handlers have been normalized. This is a good feature because it means that the code for OpenAPI documentation is not intrusive for requests handlers and does not slow down the code that handles web requests.

The `OpenAPIHandler` automatically generates portions of the specification file depending on:
* configured routes for request handlers (paths)
* configured binders for request handlers (i.e. parameters from query, request body, headers, cookies, route, etc.)
* uses the `docstring` of request handlers to obtain a default summary and description text (if not specified manually)
* tags, if the `ApiController` class is used to configure routes
* [dataclasses](https://docs.python.org/3/library/dataclasses.html) and subclasses of `Pydantic models`(https://pydantic-docs.helpmanual.io) are automatically inspected to generate `Schemas`, also supporting subclassing - meaning that the code also inspects subclasses

additionally, it exposes methods to manually configure details such as:
* summary, description, responses (which should be specified)
* deprecated methods
* ignored methods (excluded from the specification file)

When the application is bound to the OpenAPIHandler, the application answers web requests to the following paths:
* `/docs`
* `/openapi.json`
* `/openapi.yaml`

Paths can be configured when creating the instance of `OpenAPIHandler`:

```python
docs = OpenAPIHandler(
    info=Info(title="Example", version="0.0.1"),
    ui_path="/swagger-ui",
    json_spec_path="/swagger.json",
    yaml_spec_path="/swagger.yml",
)
```

![OpenAPI Simple Example](https://labeuwstacc.blob.core.windows.net/posts/openapi-simple-example.png)

### JSON specification

```json
{
    "openapi": "3.0.3",
    "info": {
        "title": "Example",
        "version": "0.0.1"
    },
    "paths": {
        "/hello": {
            "get": {
                "responses": {
                    "200": {
                        "description": "Returns Hello!"
                    }
                },
                "tags": [
                    "Greetings"
                ],
                "operationId": "hello",
                "summary": "Used to express a greeting, answer a telephone, or attract attention.",
                "description": "Used to express a greeting, answer a telephone, or attract attention."
            }
        },
        "/good-evening": {
            "get": {
                "responses": {
                    "200": {
                        "description": "Returns Good evening!"
                    }
                },
                "tags": [
                    "Greetings"
                ],
                "operationId": "good_evening",
                "summary": "Used to say hello to someone in the evening.",
                "description": "Used to say hello to someone in the evening."
            }
        }
    },
    "components": {}
}
```

### YAML specification

```yaml
openapi: 3.0.3
info:
    title: Example
    version: 0.0.1
paths:
    /hello:
        get:
            responses:
                '200':
                    description: Returns Hello!
            tags:
            - Greetings
            operationId: hello
            summary: Used to express a greeting, answer a telephone, or attract attention.
            description: Used to express a greeting, answer a telephone, or attract
                attention.
    /good-evening:
        get:
            responses:
                '200':
                    description: Returns Good evening!
            tags:
            - Greetings
            operationId: good_evening
            summary: Used to say hello to someone in the evening.
            description: Used to say hello to someone in the evening.
components: {}
```