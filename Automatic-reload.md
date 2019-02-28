One of the best features of the wonderful `Flask` web framework, is the ability to automatically restart the application when source code changes. This is extremely useful during development, as it removes the tedious and time consuming need to restart the application manually while working on the back end.

The feature comes from [`Werkzeug`](https://github.com/pallets/werkzeug), and is adopted with minor modifications in `BlackSheep`. The license of Werkzeug is included in the [file that was taken](https://github.com/RobertoPrevato/BlackSheep/blob/master/blacksheep/utils/reloader.py).

## Using hot reload in BlackSheep framework
Automatic reload is active by default when running the `Application` in `debug` mode and using a single process:

```python
from blacksheep.server import Application, ServerOptions

app = Application(ServerOptions(host='', port=44666, processes_count=1), debug=True)
```

It cannot be active when using multi processing or when `debug` flag is False, and can also be disabled using `auto_reload` parameter:

```python
from blacksheep.server import Application, ServerOptions

app = Application(ServerOptions(host='', port=44666, processes_count=1), debug=True, auto_reload=False)
```