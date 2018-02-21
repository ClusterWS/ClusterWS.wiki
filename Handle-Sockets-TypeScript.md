#### [JavaScript](https://github.com/ClusterWS/ClusterWS/wiki/Handle-Sockets) | TypeScript

**Page Content:** 
- [Listen on events from the client ](#listen-on-events-from-the-client)
- [Send events to the client](#send-events-to-the-client)
- [ClsuterWS Server reserved events](#clsuterws-server-reserved-events)

Most of the code related to WebSocket will be placed in `wss.on('connection', (socket: Socket): void => {HERE})` this event is fired when the socket is connected to the WebSocket server.

### Listen on events from the client 
To listen on events which are send from the client library user `on` method provided by `socket`:
```ts
wss.on('connection', (socket: Socket): void => {
    // Listen on method from client
    socket.on('myeventname', (data: any): void => {
       // your code to execute on event
    })
})
```

### Send events to the client 
To send message to the client library use `send` method provided by `socket`:
```ts
wss.on('connection', (socket: Socket): void => {
    // you can send any 'data'
    socket.send('nameoftheevent', data)
})
```
***Note:** do not to send events which starts with `#` or reserved events such as `disconnect`, `connect`, `error`.*

### ClsuterWS Server reserved events:
```ts
wss.on('connection', (socket: Socket): void => {
    // disconnect event is called when client has been disconnected 
    // or server did not receive pong more than 2 times
    socket.on('disconnect', (code: number, reason: string): void => {
       // your code to execute on disconnect event
    })

    // error event is called when something went wrong with socket
    socket.on('error', (err: Error): void => {
       // your code to execute on error event
    })
})
```
***Note:** that `send` method allows only direct communication `server <-> client`, don't use `send` event to communicate between different clients as it will not scale, for communication between different clients use `Pub/Sub` system.*

Also, you can identify socket which is connected the server and allow or decline connection, check **[[Middleware Functions]]** guide for this functionality.
  