To serve an SPA that uses HTML5 History API, configure files serving with a `fallback_document="index.html"` if the index file is called "index.html" (like it happens in most scenarios).

```python
from blacksheep.server import Application
from blacksheep.server.files import ServeFilesOptions

app = Application()

app.serve_files(
    ServeFilesOptions(
        "/path/to/folder/containing/spa",
        fallback_document="index.html",
    )
)
```

If the SPA uses a file with a different name, specify both index file name and fallback document to be the same:


```python
from blacksheep.server import Application
from blacksheep.server.files import ServeFilesOptions

app = Application()

app.serve_files(
    ServeFilesOptions(
        "/path/to/folder/containing/spa",
        index_document="example.html",
        fallback_document="example.html",
    )
)
```
