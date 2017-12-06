Before you start installation of **ClusterWS** you will need to generate `npm` project with `npm init`, if you already have `package.json` then you can skip this part.

1. [Installation ](#installation)
2. [Server Configuration](#server-configuration)
3. [Secure Server Configuration](#secure-server-configuration)
4. [Available configurations](#available-configurations)

### Installation 
To install **ClusterWS** simply run: 
```js
npm install --save clusterws
```

### Server Configuration
ClusterWS supports regular `http` as well as secure `https` connection you can find out about `https` in `Secure Server Configuration` block.

To start developing your server you will need to create `server.js` file with the code below (check the comments in the code for explanation).
```js
const ClusterWS = require('clusterws').ClusterWS

const clusterws = new ClusterWS({
    // Here goes configuration (check available at the bottom of document)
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
    // Here goes configuration (check available at the bottom of document)
    worker: Worker
})

function Worker() { 
    const httpServer = this.httpServer
    const socketServer = this.socketServer

    // Use your library/framework as you usually do
    const app = express()
    app.get('/home', (req, res, next) => {})

    // Connect ClusterWS and library/framework 
    httpServer.on('request', app) // this part depends on library/framework you use

    // Listen on WebSocket connection
    socketServer.on('connection', (socket) => {})
}
```

The basic server implementation is ready, now you can type `node server.js` to start the server

### Secure Server Configuration
To enable secure `https` connection you just have to add `secureProtocolOptions` in you server configuration object and expose `httpsServer` variable, the code will look like that (check the comments in the code for explanation):
```js
const ClusterWS = require('clusterws').ClusterWS

// Import your library/framework
const express = require('express')


const clusterws = new ClusterWS({
    // Here goes configuration (check available at the bottom of document)
    worker: Worker
    secureProtocolOptions : {
       key: fs.readFileSync('./path-to-your-ssl/server-key.pem'),
       cert: fs.readFileSync('./path-to-your-ssl/server-cert.pem'),
       ca: fs.readFileSync('./path-to-your-ssl/ca') // this is optional 
    }
})

function Worker() { 
    // Expose httpsServer variable
    const httpsServer = this.httpsServer
    const socketServer = this.socketServer

    // Use your library/framework as you usually do
    const app = express()
    app.get('/home', (req, res, next) => {})

    // Connect ClusterWS and library/framework use httpsServer 
    httpsServer.on('request', app) // this part depends on library/framework you use

    // Listen on WebSocket connection
    socketServer.on('connection', (socket) => {})
}
```
*To note when you enable `secureProtocolOptions` your `http` server will be disabled automatically and only `https` will be available. On client side you will need to enable secure mode.*

### Available configurations
```js
{
    worker: '{function} will scale across cores. (must be provided)',
    workers: '{number} amount of workers/clusters. (default 1)',
    port: '{number} port for your app. (default 80)',
    restartWorkerOnFail: '{boolean} will automatically restart broken workers. (default false)',
    brokerPort: '{number} don't change if is't needed. (default 9346)',
    pingInterval: '{number} how often ping will be send to the client 'ms'. (default 20000)',
    useBinary: '{boolean} will send messages between server and client using binary. (default false) ',
    machineScale : {
        master: '{boolean} sets for the main server to which all other connects. (default false)',
        port: '{number} port to which servers connect, port sets in master:true. (must be provided)',
        url: '{string} provides only if it is not master:true, url to the master:true server. (optional)',
        externalKey: '{string} uses for security reason. (optional)'
    },
    secureProtocolOptions:{
        key: '{string} certificates. (must be provided)',
        cert: '{string} certificates. (must be provided)',
        ca: '{string} certificates. (optional)'
    }
}
```

