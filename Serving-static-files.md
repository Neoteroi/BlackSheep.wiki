BlackSheep implements two models to serve static files:
* dynamic mode
* static mode

In dynamic mode, a match-all route ("*") is configured in the application router for `GET` and `HEAD`, and files are read dynamically from a configured folder upon web requests. 

In static mode, existing files inside a desired folder are listed at application startup and exact routes to match their names are configured in the application router. By default, files smaller than 10MB are read once from file system and kept in memory during application lifetime. Bigger files are still read from file system upon web requests and returned to client with chunked encoding.

## Dynamic mode
In this example, files under a folder called `example` are served dynamically. Since `discovery` parameter is `True`, the route handler returns the list of files, when URL path matches the name of a folder. If it was `False` (default), `404 Not Found` would be returned for folders.

```python
from blacksheep.server import Application

app = Application()

app.serve_files('example', discovery=True)

app.start()
```

> **Note about dynamic mode:** The current implementation is simple and might be suitable only for applications without high traffic. For high throughput it's recommended to use an HTTP Proxy Server like NGINX to serve static files, and redirect only web requests that require dynamic processing to a web application.

## Static mode
In this example, files under a folder called `static` are read at application startup (up to 10MB each) and kept in memory. Files bigger than 10MB are instead read by chunk and yielded with chunked encoding, dynamically. Routes are configured statically for exact file names. This scenario is suitable to serve static assets for `SPA`; for files don't change during application lifetime.

```python
from blacksheep.server import Application

app = Application()

app.serve_static_files('static')

app.start()
```

> **Note:** `discovery` mode is currently not implemented for static files: it is not possible to return folder information with a list of contents, as it is instead for dynamic mode.

## Extensions
Both in dynamic and static mode, only files with configured extension are served to the client. By default, only files with these extensions are served (case insensitive check):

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

app.serve_static_files('folder_name_two', extensions={'.foo', '.as-you-desire'})
```

## ETag and If-None-Match
`ETag`, `If-None-Match` and HTTP Status 304 Not Modified are handled automatically, as well as support for `HEAD` requests returning only headers with information about the files.

## Configurable Cache-Control
To control `Cache-Control` `max-age` HTTP header, use `cache_max_age` parameter (defaults to 10800 seconds).

```python
app.serve_static_files('folder_name', cache_max_age=90000)
```