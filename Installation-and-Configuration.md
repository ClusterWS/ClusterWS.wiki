### Installation 
Before you start installation of **ClusterWS** you will need to generate `npm` project with `npm init`, if you already have `package.json` then you can skip this part.

To install **ClusterWS** simply run: 
```js
npm install --save clusterws
```

### Server Configuration
To start developing your server you will need to create `server.js` file with the code below (check the comments in the code for explanation).
```js
const ClusterWS = require('clusterws').ClusterWS

const clusterws = new ClusterWS({
    // Here goes all configuration for the server
    worker: Worker
})

function Worker() { 
    const httpServer = this.httpServer
    const socketServer = this.socketServer

    // Listen on WebSocket connection
    socketServer.on('connection', (socket) => {})
}
```

You may also want to add library/framework to handle REST requests like `Exrpess`, `Koa`, `Restify`, `...`.  You can do it like that (check the comments in the code for explanation).
```js
const ClusterWS = require('clusterws').ClusterWS

// Import your library/framework
const express = require('express')


const clusterws = new ClusterWS({
    // Here goes all configuration for the server
    worker: Worker
})

function Worker() { 
    const httpServer = this.httpServer
    const socketServer = this.socketServer

    // Use your library/framework as you usually do
    const app = express()
    app.get('/home', (req, res, next) => {})

    // Connect ClusterWS and library/framework 
    httpServer.on('request', app) // this part may defer (depends on library/framework you use)

    // Listen on WebSocket connection
    socketServer.on('connection', (socket) => {})
}
```
