BlackSheep supports built-in dependency injection for request handlers. The `application` object exposes a `services` property, which is bound to every handled request.

When a request handler defines a parameter whose name, or type annotation, can be found in the `services` object of the application at start up time, this service is automatically injected to the function call of the request handler.

By default the `services` object is a simple dictionary, but it can be replaced by any object implementing a `get(item)` method. This is to not add an additional dependency to `BlackSheep` framework. It is recommended to adopt a solution for dependency injection, like [rodi](https://github.com/RobertoPrevato/rodi), which is a library from the same author of BlackSheep framework.

The injection of services is a part of the feature documented as [`Handlers normalization`](https://github.com/RobertoPrevato/BlackSheep/wiki/Handlers-normalization).
