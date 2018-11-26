BlackSheep support application events, currently two kind of events are handler: `on_start` and `on_stop`, for example:

```python
async def before_start(app):
    print('[*] Sleeping a bit...')
    await asyncio.sleep(1)


app.on_start += before_start


async def on_stop(app):
    print('[*] Sleeping a bit... again')
    await asyncio.sleep(1)


app.on_stop += on_stop
```

These events can be used to configure dependencies, such as db connections pools in the instance of the application.