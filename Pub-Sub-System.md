**ClusterWS Pub/Sub System** is the only way to communicate between different users which are connected to different machines and/or processes.

All main functionality of **Pub/Sub System** has placed in the Client Libraries as well as documentation. In **ClusterWS Server** you have a couple of things which you can do with Pub/Sub.

### Publish Message from Server to Channels
To publish any messages to any channels you have, use `publish` method which is provided by `wss` (WebSocket Server):
```js
// data can be anything you want
wss.publish('any channel name', data)
```

There is also a way to allow or not allow to subscribe to the channels for specific users and communicate between workers in your server through a private channel (allow to build shared state). All of that you can find in **[[Middlewares]]** guide.