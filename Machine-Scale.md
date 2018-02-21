**ClusterWS* supports Horizontal Scaling out of the box. You just need to make proper configuration to enable scaling.

The main concept of Horizontal Scaling is that each of your servers can be `Master Server` and all of your servers should be `Child Server`.

**Master Server** - The server responsible for delivering messages across all of your child servers (all of your child servers should be connected to all master servers)

**Child Server** - The server which connects to the Master Server and responsible for receiving messages and passing it the the internal Brokers.

Lest start with an example:


  



## This guide is outdated (will be updated soon). Does not work with v2+

ClusterWS supports Machine Scale out of the box, that means you do not need to install anything, only make proper configurations for your servers.

To make it easier to understand we are going to provide `master` and `child` configuration.

*Note: We are going to do everything in one folder on one machine and call master server file `server.js` and child server file `server-child.js`, you can call it any way you want and build each server in its own folders and execute on its own machines.*

### 1. Create Main Server 
First you will need to create main (`master: true`) server `server.js` with:
```js
const ClusterWS = require('clusterws')

const clusterws = new ClusterWS({
     worker: Worker,
     scaleOptions: {
        master: true,
        port: 8888
     }
})

function Worker() { 
    const wss = this.wss
    const server = this.server
 
    // Listen on WebSocket connection
    wss.on('connection', (socket) => {})
}
```

### 2. Create child server
Child server will be a bit different from `master` one, (we are going to do everything in one folder you can do it anywhere you want), so create `server-child.js`, also we will need to change default `port` and `brokerPort` as we are running on the same machine, if you will run `server.js` and `server-child.js` on different machines then you do not have to change:

```js
const ClusterWS = require('clusterws')

const clusterws = new ClusterWS({
     port: 8001,
     brokerPort: 8002 ,
     worker: Worker,
     scaleOptions: {
        port: 8888,
        url: 'localhost'
     }
})

function Worker() { 
    const wss = this.wss
    const server = this.server
 
    // Listen on WebSocket connection
    wss.on('connection', (socket) => {})
}
```

That is it, you have scaled on 2 servers (you can copy and paste `server-child.js` file to create as many servers as you want, just note that if you run/test it on the same machine you must change `port` and `brokerPort` for each `server-child` copy)

To run it just execute 
```js
// in one terminal
node server.js

// and in another terminal
node server-child.js
```

Just to check that servers are connected you need to stop the master server and check the console for child servers, there should be a message `Something went wrong, socket will be reconnected as soon as possible` and as soon as you start master server again you will get `Socket has been reconnected` message. 



