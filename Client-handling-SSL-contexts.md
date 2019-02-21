The HTTP Client implemented in BlackSheep uses `ca` authority from [`certifi` package](https://pypi.org/project/certifi/). SSL Context is safe by default, meaning that HTTPS involves verification of certificates.

Certifi website: [https://certifi.io/en/latest/](https://certifi.io/en/latest/).

To override the handling of SSL Context, use the `ssl` parameter when instantiating a `ClientSession`:

```python
from blacksheep.client import ClientSession

client = ClientSession(ssl=...)
```