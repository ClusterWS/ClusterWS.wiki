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

### Listen to any channels
You can use `setWatcher` function to listen on any channel you want:
```js
// ! be careful do not execute on connection event without understanding what you 
// are doing as it will create new listener to the same channel on each new connection
wss.setWatcher('channel name', (message) => { 
   // your code to execute on message
})

wss.on('connection', (socket) => {})
```

To unsubscribe from the channel use `removeWatcher` function:
```js
wss.removeWatcher('channel name')
```
***Note:** `wss.setWatcher` function affects performance, by default broker will not send message to the server if no clients from that server subscribed to this particular channel, `wss.setWatcher` creates this subscriber even if no clients have subscribed to the channel from this server broker still will emit message to inform server.*


More functionality available in **[[Middleware Functions]]** guide check it out.