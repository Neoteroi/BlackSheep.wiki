The server implementation in BlackSheep supports SSL certificates, to serve over HTTPS.
This page describes how to configure an SSL certificate for a server, and also how to configure a self-signed SSL certificate for local development, using `openssl` tool.

## Using HTTPS
When configuring your `blacksheep.server.Application` object, include the configuration to use a certificate. The solution is using the built-in `ssl.SSLContext` class, therefore the certificate and key arguments are file paths. In the example below the certificate and key are in the same folder where the server is executing.

```python
from blacksheep.server import Application, ServerOptions

app = Application(options=ServerOptions(host='localhost', port=443))

app.use_server_cert('yourcertificate.crt', 'yourcertificate.key')
```

### Alternative:
To have more control, create the instance of `ssl.SSLContext` and pass it to the `ServerOptions` constructor.

```python
import ssl
from blacksheep.server import Application, ServerOptions

context = ssl.create_default_context(ssl.Purpose.CLIENT_AUTH)
context.load_cert_chain(certfile='yourcertificate.crt', keyfile='yourcertificate.crt')

app = Application(options=ServerOptions(host='localhost', port=443, ssl_context=context))
```

## How to create a self-signed certificate for local development
*1.* Generate a private key and a certificate
```bash
openssl req -x509 -newkey rsa:4096 -sha256 -days 3650 -nodes -keyout yourlocalhost.key -out yourlocalhost.crt -subj /CN=localhost -addext subjectAltName=DNS:localhost,IP:127.0.0.1
```

*2.* Configure your web application to use them, like described above. At this point your web application is already able to handle requests and responses over HTTPS, but your browsers won't trust the certificate. All complex work is done inside `asyncio`: the SSLContext is used in the [`asyncio.loop.create_server`](https://docs.python.org/3/library/asyncio-eventloop.html#asyncio.loop.create_server) function.

*3.* Import the certificate in your browser, configuring it as trusted. For example, in Opera and Chrome just look for 'certificates' and use the `Import` feature to import `yourlocalhost.crt`. Additional configuration is needed for `Firefox` (not covered here).