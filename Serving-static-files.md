```python
from blacksheep.server import Application
from blacksheep.server.files import ServeFilesOptions

app = Application()

# serve files contained in a "static" folder relative to the server cwd
app.serve_files(ServeFilesOptions("static"))
```

When serving files this way, a match-all route ("*") is configured in the application router for `GET` and `HEAD`, and files are read from the configured folder upon web requests. 

It is also possible to serve static files from sub-folders:

```python
app.serve_files(ServeFilesOptions("app/static"))
```

Enable file discovery (in such case, requests for directories will generate an HTML response with a list of files):

```python
app.serve_files(ServeFilesOptions("app/static", discovery=True))
```

BlackSheep also supports serving static files from multiple folders, and specifying a prefix for the
route path:

```python
app = Application()

# serve files contained in a "static" folder relative to the server cwd
app.serve_files(ServeFilesOptions("app/images", root_path="images"))
app.serve_files(ServeFilesOptions("app/videos", root_path="videos"))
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
app.serve_files(ServeFilesOptions("static", extensions={'.foo', '.config'}))
```

## Accept-Ranges and Range requests
Range requests are enabled and handled by default (since version `0.2.1`), meaning that BlackSheep supports serving big files with pause and resume feature, and serving videos with the possibility to jump to specific points.

## ETag and If-None-Match
`ETag`, `If-None-Match` and HTTP Status 304 Not Modified are handled automatically, as well as support for `HEAD` requests returning only headers with information about the files.

## Configurable Cache-Control
To control `Cache-Control` `max-age` HTTP header, use `cache_time` parameter (defaults to 10800 seconds).

```python
app.serve_files(ServeFilesOptions("static", cache_time=90000))
```