**ClusterWS** allows easy way to create and use scalable WebSockets, most of the code related to Websocket will be placed in `socketServer.on('connection', (socket) => {})` function from the set up guide. 

1. [Listen on events from client](#listen-on-events-from-client)
2. [Send events to the client](#send-events-to-the-client)
3. [Verify connecting user](#verify-connecting-user)

### Listen on events from client 
To listen on events which are send from client library user `on` method:
```js
....
socketServer.on('connection', (socket) => {
    // Listen on method from client
    socket.on('myeventname', (data) => {
       // your code to execute on event
    })
})
....
```

ClsuterWS reserved `on` events:
```js
....
socketServer.on('connection', (socket) => {
    // disconnect event is called when client disconnects 
    // or server did not receive pong more than 2 times
    socket.on('disconnect', (code, reason) => {
       // your code to execute on disconnect event
    })

    // error event is called when some thing went wrong with socket
    socket.on('error', (err) => {
       // your code to execute on error event
    })
})
....
```

### Send events to the client 
To send message to the client library use `send` method:
```js
....
socketServer.on('connection', (socket) => {
    // data can be any type you want
    socket.send('nameoftheevent', data)
})
....
```

*Try to do not send events which starts with `#` or reserved `disconnect`, `connect`, `error` events.*
***Also to note that `send` method allows only direct communication `server <-> client`, don't use `send` event to communicate between different clients as it will not work at scale, for communication between different clients use Pub/Sub system.***

### Intercept/Verify connecting user
You can verify user before user is connected to WebSocket by `socketServer.setMiddleware('verifyConnection', (info, callback)=>{})`
```js
socketServer.setMiddleware('verifyConnection', (info, next)=>{
     // you can stop connection by passing false in callback
     next(false) // socketServer.on('connection') won't be called

     // or you can proceed it by passing true in callback
     next(true)

     // you can use variable info to find different values and compare for example origin
     console.log(info.origin) // ex: https://localhost
})

socketServer.on('connection', (socket) => {})
```



  