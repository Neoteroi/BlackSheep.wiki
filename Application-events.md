BlackSheep implements application events, currently two kind of events are handled: `on_start` and `on_stop`. These two events can be used to configure dependencies and dispose them when the application stops, such as db connections pools.
A basic example to illustrate how to register event handlers to `on_start` and `on_stop` events is as follows:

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

Many event handlers can be registered to the same event. Event handlers are executed in the same order as they are registered.