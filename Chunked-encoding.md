Following examples demonstrate how chunked encoding can be used in responses: defining an `Content` object bound to a generator yielding bytes. Examples below show both a regular generator and an asynchronous generator:

```python
@app.router.get('/chunked-text')
async def get_chunked_text(request):
    def chunk_text():
        yield b'Lorem'
        yield b'ipsum'
        yield b'dolor'
        yield b'sit'
        yield b'amet'

    return Response(200, content=Content(b'text/plain', data=chunk_text))

@app.router.get('/chunked-text-async-generator')
async def get_chunked_text(request):
    async def chunk_example():
        yield b'Lorem'
        await asyncio.sleep(0.1)
        yield b'ipsum'
        await asyncio.sleep(0.1)
        yield b'dolor'
        await asyncio.sleep(0.1)
        yield b'sit'
        await asyncio.sleep(0.1)
        yield b'amet'

    return Response(200, content=Content(b'text/plain', data=chunk_text))
```

When serving static files, chunked encoding is used by default
