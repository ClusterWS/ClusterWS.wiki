**ClusterWS Pub/Sub System** is the only way to communicate between different users which are connected to different machines and/or processes.

***Examples are available in [ClusterWS-Examples repository](https://github.com/ClusterWS/ClusterWS-Examples).***

All main functionality of **Pub/Sub System** has been placed in the Client Libraries as well as documentation.

### Publish Message from the Server to any Channels
To publish any messages to any channels use `publish` method which is provided by `wss` (WebSocket Server):
```js
// data can be anything you want
wss.publish('any channel name', data)
```
***Note:** you can `publish` message from any place in the server where you have access to the `wss`*

More functionality available in **[[Middleware Functions]]** guide check it out.