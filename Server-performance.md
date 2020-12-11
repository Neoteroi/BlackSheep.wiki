Rounds of tests by TechEmpower from April and May 2019 demonstrate positive results, performance-wise, of BlackSheep framework.
* run from the [19th of April 2019](https://www.techempower.com/benchmarks/#section=test&runid=fa5f0eca-f8fe-4abf-9d2e-05d251fba24b&hw=ph&test=json&l=zijzen-7)
* run from the [26th of April 2019](https://www.techempower.com/benchmarks/#section=test&runid=76a34044-54d6-4349-adfe-863c2d5ae756&hw=ph&test=json&l=zijzen-7)

# NOTA BENE
These performance results were achieved with BlackSheep before its version `0.1.2`, because they were run when `BlackSheep` included an HTTP Server implementation. However they are still relevant, taking into consideration that `uvicorn` and `Starlette` achieved very similar results, and `blacksheep` can be used with `uvicorn` as HTTP Server. 

Since version `0.1.2`, BlackSheep drops its implementation of HTTP Server, and adopts ASGI - therefore abstracting the web framework from HTTP Server component, thus featuring better design. BlackSheep still uses Cython to write request and response bytes, and to parse requests and responses - therefore benefiting from static typing performance offered by Cython.

## Old description:
High performance, relatively speaking for a Python web framework (still much slower than some modern frameworks built with a statically typed language, like ASP.NET Core using C#) is mostly explained by the use of uvloop (libuv), httptools (http-parser), and asyncio. The performance is similar to the one of ASGI frameworks based on Uvicorn (like Starlette and FastAPI), using the same library for the event loop (uvloop).

The main reason why BlackSheep doesn't implement ASGI specification today, is because it uses custom extension types to handle entities such as HTTP requests, responses, headers, instead of generic types `tuple`, `dict`, and `list`. Since these built-in types are extremely efficient, it makes sense that the performance offered by these two strategies is similar.