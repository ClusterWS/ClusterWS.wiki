Here you can find all middlewares which are supported in ClusterWS and which make more secure and easier to manage your ClusterWS servers.

### Intercept/Verify connecting user
You can verify user before user is connected to WebSocket by `wss.setMiddleware('verifyConnection', (info, callback)=>{})`
```js
wss.setMiddleware('verifyConnection', (info, next)=>{
     // you can stop connection by passing false in callback
     next(false) // wss.on('connection') won't be called

     // or you can proceed it by passing true in callback
     next(true)

     // you can use variable info to find different values and compare for example origin
     console.log(info.origin) // ex: https://localhost
})

wss.on('connection', (socket) => {})
```

### Intercept/Verify Subscriptions to the channels 
You can use ClusterWS middleware to intercept any subscriptions:
```js
wss.setMiddleware('onsubscribe', (socket, channelName, next)=>{
      // Do socket/user validation in here

      next(false) // will not allow the user to subscribe to the channel

      next(true) // will subscribe user to the channel
})
```  

### Catch all messages which are published to the channels 
You can use ClusterWS middleware to catch all messages which are published to any channels:
```js
wss.setMiddleware('onpublish', (channel, data)=>{ 
    // execute any code on message 
})
```  

### Communicate across Workers
You can communicate across all workers with private communication channel:
```js
// Listen on messagess from workers
wss.setMiddleware('onMessageFromWorker', (data)=>{
    // execute any code on message form workers
})

// Send message to all workers
wss.sendToWorkers('Any message you want to send')
```  