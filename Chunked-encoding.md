# Chunked encoding
BlackSheep framework supports chunked responses through a simple api: defining an `HttpContent` object bound to a generator yielding bytes. In such case, responses are written with chunked encoding. Code fragments below show examples with both a regular generator and an asynchronous generator:

```python
@app.router.get('/chunked-text')
async def get_chunked_text(request):
    def chunk_text():
        yield b'Lorem'
        yield b'ipsum'
        yield b'dolor'
        yield b'sit'
        yield b'amet'

    return HttpResponse(200, content=HttpContent(b'text/plain', data=chunk_text))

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

    return HttpResponse(200, content=HttpContent(b'text/plain', data=chunk_text))
```
