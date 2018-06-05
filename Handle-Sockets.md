#### JavaScript | [TypeScript](https://github.com/ClusterWS/ClusterWS/wiki/Handle-Sockets-TypeScript)

**Page Content:** 
- [Listen on events from the client ](#listen-on-events-from-the-client)
- [Send events to the client](#send-events-to-the-client)
- [ClusterWS Server reserved events](#clusterws-server-reserved-events)
- [All Available Socket Functions](#all-available-socket-functions)

***Examples are available in [ClusterWS-Examples repository](https://github.com/ClusterWS/ClusterWS-Examples).***

***Note:** that `send` method allows only direct  `server <-> client` communication, don't use `send` method to communicate between different clients as it will not scale, for communication between different clients use `Pub/Sub` system.*

Most of the code related to WebSocket will be placed in 
```js
wss.on('connection', (socket) => {HERE})
``` 
this event is fired when the WebSocket is connected to the WebSocket server.

### Listen on events from the client 
To listen on events which are send from the client library use `on` method provided by `socket`:
```js
wss.on('connection', (socket) => {
    // Listen on method from client
    socket.on('myeventname', (data) => {
       // your code to execute on event
    })
})
```

### Send events to the client 
To send message to the client library use `send` method provided by `socket`:
```js
wss.on('connection', (socket) => {
    // you can send any 'data'
    socket.send('nameoftheevent', data)
})
```
***Note:** do not to send events which starts with `#` or reserved events such as `disconnect`, `connect`, `error`.*

### ClusterWS Server reserved events:
```js
wss.on('connection', (socket) => {
    // disconnect event is called when client has been disconnected 
    // or server did not receive pong more than 2 times
    socket.on('disconnect', (code, reason) => {
       // your code to execute on disconnect event
    })

    // error event is called when something went wrong with socket
    socket.on('error', (err) => {
       // your code to execute on error event
    })
})
```

### All Available Socket Functions:
```js
// Listen on events from the client
socket.on(event, listener)

// Send data to the socket client
socket.send(event, message)

// Close socket connection
socket.disconnect(code?, reason?)
```

Also, you can identify socket which is connected the server and allow or decline connection, check **[[Middleware Functions]]** guide for this functionality.
 


  