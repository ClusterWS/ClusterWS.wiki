### Prerequisites
Make sure that you have `package.json`, if not then generate `npm` project with:
```js
npm init
```

### Installation 
To install **ClusterWS** run: 
```js
npm install --save clusterws
```

### Server Configuration
**ClusterWS** supports regular `http` as well as secure `https` connection, you can find out about `https` in the `Add SSL(HTTPS) to the server` block farther below.

To start developing your server you will need to create your main server file usually called as `server.js` with (explanation is in comments):
```js
const ClusterWS = require('clusterws')

const clusterws = new ClusterWS({
    worker: Worker // Must be provided
    // Other configurations are at the bottom of the document
})

function Worker() { 
    // Get websocket server
    const wss = this.wss
    // Get https server
    const server = this.server 

    // Listen on connections to websocket server
    wss.on('connection', (socket) => {})
}
```

You also may want to add library/framework to handle REST requests like `Express`, `Koa`, `Restify`, `...`.  You can do it like that (explanation is in comments):
```js
const ClusterWS = require('clusterws')

// Import your library/framework
const express = require('express')

const clusterws = new ClusterWS({
    worker: Worker
})

function Worker() { 
    const wss = this.wss
    const server = this.server

    // Use your library/framework as you usually do
    const app = express()
    app.get('/home', (req, res, next) => {})

    // Connect ClusterWS http and yout library/framework 
    server.on('request', app)

    // Listen on WebSocket connection
    wss.on('connection', (socket) => {})
}
```

That is all what u have to do to create **ClusterWS** server. Now you can start server with
```js
node server.js
```
If u see blue letters in the console it means that everything is working fine.

### Add SSL(HTTPS) to the server
To enable secure `ssl(https)` connection you just have to add `tlsOptions` to your configurations (explanation is in comments):
```js
const ClusterWS = require('clusterws')
const express = require('express')

// Import fs to read certificates
const fs = require('fs')

const clusterws = new ClusterWS({
    worker: Worker
    // This will enable ssl
    tlsOptions: {
       // You can pass the same options as in node js https guide:
       // https://nodejs.org/api/https.html
       // example:
       key: fs.readFileSync('./path-to-your-ssl/server-key.pem'),
       cert: fs.readFileSync('./path-to-your-ssl/server-cert.pem'),
    }
})
```

*Note: when you enable `tlsOptions` don't forget to change url in the client side code from `ws://` to `wss://`. Otherwise, you won't be able to connect to the server.*

### CLusterWS Available Configurations
```js
{
    worker: '{function} will scale across cores. (must be provided)',
    workers: '{number} amount of workers/clusters. (default 1)',
    port: '{number} port for your app. (default 80)',
    restartWorkerOnFail: '{boolean} will automatically restart broken workers. (default false)',
    brokerPort: '{number} don't change if is't needed. (default 9346)',
    pingInterval: '{number} how often ping will be send to the client 'ms'. (default 20000)',
    useBinary: '{boolean} will send messages between server and client using binary. (default false) ',
    tlsOptions:{
        key: '{string} certificates. (optional)',
        cert: '{string} certificates. (optional)',
        ca: '{string} certificates. (optional)',
        pfx: '{string} certificates. (optional)',
        passphrase: '{string} certificates. (optional)'
    },

    // used only for scaling across different machines
    scaleOptions: {
        master: '{boolean} sets for the main server to which all other connects. (default false)',
        port: '{number} port to which servers connect, port sets in master:true. (must be provided)',
        url: '{string} provides only if it is not master:true, url to the master:true server. (optional)',
        externalKey: '{string} uses for security reason. (optional)'
    }
}
```

