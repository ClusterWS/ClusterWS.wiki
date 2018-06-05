#### JavaScript | [TypeScript](https://github.com/ClusterWS/ClusterWS/wiki/Middlewares-Functions-TypeScript)

**Page Content:** 
- [Verify Connecting User](#verify-connecting-user)
- [Verify Subscribing User](#verify-subscribing-user)
- [Listen to all Publish events on the Server](#listen-to-all-publish-events)
- [Communicate between Workers and Machines](#communicate-between-workers-and-machines)

***Examples are available in [ClusterWS-Examples repository](https://github.com/ClusterWS/ClusterWS-Examples).***

Here you can find all middlewares which are supported in **ClusterWS**. `setMiddleware` function should be called outside of `wss.on('connection', (socket) => {})`, example:
```js
// setMiddleware code
wss.setMiddleware('middleware name', () => {})

// listen on connection to websocket server
wss.on('connection', (socket) => {})
```

## Verify Connecting User 
If you want to verify the user which is trying to connect to the WebSocket Server you can use `verifyConnection` middleware function. 
```js
wss.setMiddleware('verifyConnection', (info, next) => {
     // stop user from connecting to WebSocket Server
     next(false) // wss.on('connection') won't be called

     // or you can proceed it by passing true in callback
     next(true)

     // you can use variable info to find different values and compare for example origin
     console.log(info.origin) // ex: https://localhost
})
```

## Verify Subscribing User 
You can verify user which is trying to subscribe to the channels by using `onSubscribe` middleware function:
```js
wss.setMiddleware('onSubscribe', (socket, channel, next) => {
      // You can do validation in here

      // will not subscribe user to the channel
      next(false) 

      // will subscribe user to the channel
      next(true) 
})
```  

## Listen to all Publish events
You can use `onPublish` middleware function to catch all messages which are published to the channels (only if this channel exist on this particular server, worker)
```js
wss.setMiddleware('onPublish', (channel, data) => { 
    // channel: name of the channel
    // data: data which is published to the channel
})
```  

## Communicate between Workers and Machines
You can communicate across all workers (including on the other machines) through the private communication channel:
```js
// Listen on messages from workers
wss.setMiddleware('onMessageFromWorker', (data) => {
    // execute any code on message form workers
})

// Send message to all workers including current one
// you can call this method from everywhere in your code
wss.publishToWorkers('Any message you want to send')
```  
