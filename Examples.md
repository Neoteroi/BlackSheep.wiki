Basic example with single route:
```python
from datetime import datetime
from blacksheep.server import Application
from blacksheep import HttpResponse, TextContent


app = Application()

@app.route('/')
async def home(request):
    return HttpResponse(200, content=TextContent(f'Hello, World! {datetime.utcnow().isoformat()}'))

app.start()
```

# Returning HTML content
```python
from datetime import datetime
from blacksheep.server import Application
from blacksheep import HttpResponse, HtmlContent


app = Application()

@app.route('/')
async def home(request):
    return HttpResponse(200, content=HtmlContent('<html><!-- html here --></html>'))

app.start()
```
