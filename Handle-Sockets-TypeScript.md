#### [JavaScript](https://github.com/ClusterWS/ClusterWS/wiki/Handle-Sockets) | TypeScript

Most of the code related to WebSocket communication usually will be placed in `wss.on('connection', (socket: Socket) => {})` this event is fired when a socket is connected to the WebSocket server.

### Listen on events from the client 
To listen on events which are send from the client library user `on` method:
```ts
wss.on('connection', (socket: Socket) => {
    // Listen on method from client
    socket.on('myeventname', (data: any) => {
       // your code to execute on event
    })
})
```

### Send events to the client 
To send message to the client library use `send` method:
```js
wss.on('connection', (socket: Socket) => {
    // you can send any type of data
    socket.send('nameoftheevent', data)
})
```
***Note:** do not to send events which starts with `#` or reserved events such as `disconnect`, `connect`, `error`.*

### ClsuterWS reserved events:
```js
wss.on('connection', (socket: Socket) => {
    // disconnect event is called when client has been disconnected 
    // or server did not receive pong more than 2 times
    socket.on('disconnect', (code: number, reason: string) => {
       // your code to execute on disconnect event
    })

    // error event is called when something went wrong with socket
    socket.on('error', (err: Error) => {
       // your code to execute on error event
    })
})
```

***Note:** that `send` method allows only direct communication `server <-> client`, don't use `send` event to communicate between different clients as it will scale, for communication between different clients use Pub/Sub system.*

Also, you can identify socket which is connected the server and allow or decline connection, check **[[Middlewares]]** guide for this functionality.
  