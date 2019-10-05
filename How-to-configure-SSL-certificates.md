To use a server SSL certificate during local development (to use HTTPS in your localhost), refer to the documentation of the ASGI HTTP Server of your choice. BlackSheep web framework is abstracted from handling connections, therefore it is not concerned with handling SSL Contexts. The HTTP client in BlackSheep, instead, is still concerned with these operations, and by default uses a safe SSL context with trusted certificates from [`certifi` package](https://github.com/certifi/python-certifi).

## How to create a self-signed certificate for local development
*1.* Generate a private key and a certificate (here code for `openssl` tool)
```bash
openssl req -x509 -newkey rsa:4096 -sha256 -days 3650 -nodes -keyout example.key -out example.crt -subj /CN=localhost -addext subjectAltName=DNS:localhost,IP:127.0.0.1
```

*2.* Configure your web application to use them, like described in the HTTP server of your choice. For example, for Uvicorn the documentation is described here: [https://www.uvicorn.org/settings/](https://www.uvicorn.org/settings/). Once configured, your web application is able to handle requests and responses over HTTPS, but your browsers won't trust the certificate.

*3.* Import the certificate in your browser, configuring it as trusted. For example, in Opera and Chrome go to `Settings`, look for 'certificates'; go to this section and use the `Import` feature to import `example.crt`. Additional configuration is needed for `Firefox` (not covered here).