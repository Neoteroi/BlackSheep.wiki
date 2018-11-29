In 2016 I read the article [uvloop: Blazing fast Python networking](https://magic.io/blog/uvloop-blazing-fast-python-networking/) by Yury Selivanov. I got interested in `Cython`, and fascinated with `uvloop`, which is a wrapper to use `libuv` networking library in Python, and `httptools`, wrapper for `HTTP Parser` C library used in Node.js.

In my private time I was already using `Node.js` and, with Python, `aiohttp` and `asyncio` to implement API doing non-blocking IO operations. In the past I used `Flask` when coding in Python, admiring its design and clean code API. 

In 2017 I studied several Python manuals, among them [Cython, A Guide for Python Programmers](http://shop.oreilly.com/product/0636920033431.do) by Kurt Smith.
At work I always used `C#` in the last seven years, and in 2017 I started using `ASP.NET Core` regularly: the newest web framework from Microsoft, which by the way uses a new server from Microsoft: `Kestrel`, which internally uses `libuv`, too, like `uvloop`.

In 2018 I started considering to write a web framework, built on what Yury Selivanov did. The basic idea was to write base classes to handle HTTP header, requests, responses and contents with `Cython`, taking benefit from static typing and compilation, for those operations that are done more often in a web framework: like parsing headers and request bodies, writing responses.

Then, I saw the work done by Tom Christie with `uvicorn` (web framework built on top of Selivanov's work: `uvloop` and `httptools`) and `Starlette`. I studied the source code of these frameworks and considered contributing to Christie's projects and work on cythonized components for his frameworks. Shortly after I abandoned this idea, because Christie is recommending Python community to adopt a standard API he designed, `ASGI` (like a `WSGI` for asynchronous web frameworks), that relies on dictionaries and reduces opportunities for static typing optimizations. I admire Christie's work but I was interested in something else.

I started the implementation of my framework in August 2018, during summer holidays. I then suspended my development, to dedicate myself on other libraries for Python (`roconfiguration` to handle configuration sources and roots, `rodi` for dependency injection, `rolog` for asynchronous logging, `rocore` with core features).

A few months later, Frank Vieira published `Vibora`: a web framework built on Selivanov's work, relying heavily on Cython and optimization granted by static typing for operations that are common in web frameworks. Vibora is a beta, but it obtained a big visibility in Python community: the project got more than four thousands stars in GitHub in a few days. Vieira did exactly the same thing that I had in mind: we surely followed a similar reasoning after being influenced by Selivanov.

I analyzed Vibora's code, learning many things about `Cython`. Even though we started from similar reasoning, Frank Vieira's project is more ambitious and has a wider scope than the framework I had in mind. Vibora includes:
* sessions in its core package, while I am interested in session-less APIs, and currently I am postponing support for sessions for the future (lately I only worked on session-less apis using JWT Bearer tokens)
* Cythonized template engine, while I am not interested in writing a new template engine on the server side, since in the last years I always created SPA that built HTML on the client side (in other words, integrating with Jinja2 is perfect solution for the scope of my project)
* built-in caching mechanism, while I am not interested in including in-memory caching mechanism inside the core project of my web framework: anything like this should reside in a dedicated library, in my opinion

Between October and November 2018 I continued working on my web framework, releasing a beta version at the end of November. I decided for the name `BlackSheep`, both thinking about the animal, and a song from `Sunn O))) and Boris` (`The Sinking Belle Black Sheep` and `The Sinking Belle Blue Sheep`).
I am planning to release a pure Python implementation of my web framework, with name `BlueSheep`.