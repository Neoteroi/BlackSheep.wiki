Following examples demonstrate how chunked encoding can be used in responses: defining an `Content` object bound to a generator yielding bytes. Examples below show both a regular generator and an asynchronous generator:

```python
import asyncio
from blacksheep.contents import StreamedContent
from blacksheep.messages import Response
from blacksheep.server import Application

app = Application(show_error_details=True)


@app.router.get("/chunked-text")
async def get_chunked_text(request):
    async def provider():
        yield b"Lorem "
        await asyncio.sleep(0.01)
        yield b"ipsum"
        await asyncio.sleep(0.01)
        yield b" dolor"
        yield b" sit"
        yield b""

    return Response(200, content=StreamedContent(b"text/plain", provider))
```

When serving static files, chunked encoding is used by default
