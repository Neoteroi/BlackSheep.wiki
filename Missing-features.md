## Planned for development

* Support for accept-range and bytes ranges
* Automatic handling of gzip and deflate
* CORS middleware and strategy to handle their configuration
* Support for `Windows` (requires support for disabling `uvloop` and falling back to built-in event loop)
* Support for `PyPy` (requires support for alternatives to `uvloop`, since currently it is not stable under PyPy)
* Middleware for JWT Bearer token authentication (OAuth 2)
* Middleware for antiforgery token
* Middleware for OpenID Connect challenge

---

# Not planned for development:

### Sessions
Support for sessions is currently out of the scope of the project. `BlackSheep` targets sessionless apis using JWT Bearer authentication. Implementation of code to help handling OpenID Connect challenge and OAuth has precedence.

### Proxies
Support for proxies is currently out of the scope of `BlackSheep` framework.

### WebSockets
`BlackSheep` implements minimal handling of `Upgrade` requests and `101 Switching Protocols` responses, but implementation of WebSockets protocol is out of the scope of the framework. For those who desire to use a mixed HTTP / WebSocket library, it is recommended to use alternatives. An excellent implementation of WebSocket protocol is [websockets](https://pypi.org/project/websockets/), this can be used along with `BlackSheep` to handle web sockets.