**Pub/Sub System** is the only way in **ClusterWS** to communicate between different users which are connected to different machines and/or processes, as it mentions on the main page you can not do the same with simple send event. 

**Pub/Sub** works pretty simple, you `subscribe to the channel => listen on all messages which comes to the channel => publish your messages to the channel`, basically this is almost all what you can do (also un subscribe from the channel).

You can create as many channels as you want (you can create unique channels for each user). By cratering unique channel for each user you allow to make private communication with this user, for example you want to send just one message from one user to another, for that you can use private channel which is for example unique `user ID`.

You can subscribe(create) channels only from client libraries (not from the server), however you have some functionality on the server to verify subscription(creation) and stop it if wrong person will try to subscribe, also you can publish messages to any channels you want from the server.

### Publish Message from Server to Channel
It is very easy to do, you just need to call `publish` method from `socketServer`:
```js
socketServer.publish('anychannelname', dataYouWantToPublish)
```
### Intercept/verify Subscriptions to the channels 
You can use ClusterWS middleware to intercept any subscriptions to the channel and be able to stop them if needed:
```js
socketServer.setMiddleware('onsubscribe', (socket, channelName, next)=>{
      // Do socket/user validation in here

      next(false) // will not allow user to subscribe to the channel

      next(true) // will subscribe user to the channel
})
```  