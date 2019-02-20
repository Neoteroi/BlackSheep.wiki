This is a list of missing features, planned for development:

* Support for Proxies
* Support for WebSockets
* Handling of `X-Forwarded-For` header and well-known proxies (middleware) to get client-ip of web requests
* Support for [`HTTP 100 Continue`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/100)
* CORS middleware and strategy to handle their configuration
* Support for accept-range and bytes ranges
* Automatic handling of gzip and deflate
* Support for `Windows` (requires support for disabling `uvloop` and falling back to built-in event loop)
* Middleware for antiforgery token
* Middleware for JWT Bearer token authentication