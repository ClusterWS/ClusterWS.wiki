#### [JavaScript](https://github.com/ClusterWS/ClusterWS/wiki/Middleware-Functions) | TypeScript

Here you can find all middlewares which are supported in **ClusterWS**. `setMiddleware` function should be called outside of `wss.on('connection', (socket: Socket) => {})`:
```ts
// setMiddleware code
wss.setMiddleware('middleware name', () => {})

// listen on connection to websocket server
wss.on('connection', (socket: Socket) => {})
```
***Note:** order is not important*

## Verify Connecting User 
If in your application u want to verify if the user which is connecting to the WebSocket Server is the right one before the user is connected you can use `verifyConnection` middleware. 
```ts
wss.setMiddleware('verifyConnection', (info: CustomObject, next: Listener) => {
     // you can stop connection by passing false in callback
     next(false) // wss.on('connection') won't be called

     // or you can proceed it by passing true in callback
     next(true)

     // you can use variable info to find different values and compare for example origin
     console.log(info.origin) // ex: https://localhost
})
```

## Verify Subscribing User 
You can verify if the user is allowed to subscribe to the channel by using `onSubscribe` middleware:
```ts
wss.setMiddleware('onSubscribe', (socket: Socket, channel: string, next: Listener) => {
      // Do socket/user validation in here

      next(false) // will not allow the user to subscribe to the channel

      next(true) // will subscribe user to the channel
})
```  

## Listen to all Publish events
You can use `onPublish` middleware to catch all the messages and channels to which they were published across all workers, servers.
```ts
wss.setMiddleware('onPublish', (channel: string, data: any) => { 
    // channel: name of the channel
    // data: data which were published to the channel
})
```  
***Note:** you will get the message only if one of the users from this particular server is subscribed to this particular channel.*

## Communicate between Workers and Machines
You can communicate across all workers (including on other machines) through the private communication channel:
```ts
// Listen on messages from workers
wss.setMiddleware('onMessageFromWorker', (data: any) => {
    // execute any code on message form workers
})

// Send message to all workers from current worker
// you can call this method from everywhere in the Worker server
wss.publishToWorkers('Any message you want to send to all workers on all machines')
```  