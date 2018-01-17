In **ClusterWS**, **Pub/Sub System** is the only way to communicate between different users which are connected to different machines and/or processes.

**Pub/Sub** works pretty simple, you `subscribe to the channel => listen on all messages which come to the channel => publish your messages to the channel`, basically, this is all.

You can create as many channels as you want (you can create unique channels for each user). By catering unique channel for each user you allow to make private communication with this user, for example, you want to send just one message from one user to another, for that you can use the private channel for more information check Client to Client communication guide from the client libraries.

You can subscribe(create) channels only from the client libraries (not from the server), however, you have some functionality on the server to verify subscription(creation) and stop it if the wrong person will try to subscribe, also you can publish messages to any channels you want from the server.

### Publish Message from Server to Channel
It is very easy to do, you just need to call `publish` method from `wss`:
```js
wss.publish('any channel name', dataYouWantToPublish)
```

Check **[[Middlewares]]** for addition functionality.