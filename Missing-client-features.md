This is a list of missing client features.

## Planned for development

* Handling of HTTP 1xx informational statuses
* Support for [`HTTP 100 Continue`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/100)
* Support for accept-range and bytes ranges
* Automatic handling of gzip and deflate

## Not planned for development:

### Proxies
Support for proxies is currently out of the scope of `BlackSheep`.

### Support for WebSockets
`BlackSheep` only implements minimal handling of `Upgrade` requests and `101 Switching Protocols` responses, implementation of WebSockets protocol is out of the scope of the web framework. For those who desire to use a mixed HTTP / WebSocket library, it is recommended to use alternatives. An excellent implementation of WebSocket protocol is [websockets](https://pypi.org/project/websockets/), this can be used along with `BlackSheep` to handle web sockets.