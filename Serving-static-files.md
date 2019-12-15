BlackSheep supports serving static files.

```python
app.serve_files('static', discovery=True)
```

In dynamic mode, a match-all route ("*") is configured in the application router for `GET` and `HEAD`, and files are read dynamically from a configured folder upon web requests. 

## Dynamic mode
In this example, files under a folder called `example` are served dynamically. Since `discovery` parameter is `True`, the route handler returns the list of files, when URL path matches the name of a folder. If it was `False` (default), `404 Not Found` would be returned for folders.

```python
from blacksheep.server import Application

app = Application()

app.serve_files('example', discovery=True)

app.start()
```

## File extensions
Only files with configured extension are served to the client. By default, only files with these extensions are served (case insensitive check):

```python
'.txt',
'.css',
'.js',
'.jpeg',
'.jpg',
'.html',
'.ico',
'.png',
'.woff',
'.woff2',
'.ttf',
'.eot',
'.svg',
'.mp4',
'.mp3'
```

To configure extensions, use the dedicated parameter:
```python
app.serve_files('folder_name_one', extensions={'.foo', '.as-you-desire'})
```

## Accept-Ranges and Range requests
Range requests are enabled and handled by default (since version `0.2.1`), meaning that BlackSheep supports serving big files with pause and resume feature, and serving videos with the possibility to jump to specific points.

## ETag and If-None-Match
`ETag`, `If-None-Match` and HTTP Status 304 Not Modified are handled automatically, as well as support for `HEAD` requests returning only headers with information about the files.

## Configurable Cache-Control
To control `Cache-Control` `max-age` HTTP header, use `cache_max_age` parameter (defaults to 10800 seconds).

```python
app.serve_files('folder_name', cache_max_age=90000)
```