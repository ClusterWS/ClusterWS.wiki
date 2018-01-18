Here you can find all middlewares which are supported in **ClusterWS**. `setMiddleware` function should be called outside of `wss.on('connection', (socket) => {})`:
```js
// setMiddleware code
wss.setMiddleware('middleware name', ()=>{})

// listen on connection to websocket server
wss.on('connection', (socket) => {})
```
***Note:** order is not important*

## Verify Connecting User 
If in your application u want to verify if the user which is connecting to the WebSocket Server is the right one before the user is connected you can use `verifyConnection` middleware. 
```js
wss.setMiddleware('verifyConnection', (info, next)=>{
     // you can stop connection by passing false in callback
     next(false) // wss.on('connection') won't be called

     // or you can proceed it by passing true in callback
     next(true)

     // you can use variable info to find different values and compare for example origin
     console.log(info.origin) // ex: https://localhost
})
```

## Verify Subscribing User 
You can verify if the user is allowed to subscribe to the channel by using `onsubscribe` middleware:
```js
wss.setMiddleware('onsubscribe', (socket, channel, next)=>{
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