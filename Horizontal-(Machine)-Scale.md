**ClusterWS** supports Horizontal Scaling out of the box. You just need to make proper configuration to enable scaling.

***Examples are available in [ClusterWS-Examples repository](https://github.com/ClusterWS/ClusterWS-Examples).***

*The main concept of Horizontal Scaling is that each of your servers can be `Master Server` and all of your servers should be `Child Server`.*

**Master Server** - The server responsible for delivering messages across all of your child servers (all of your child servers should be connected to all master servers)

**Child Server** - The server which connects to the Master Server and responsible for receiving messages and passing it the the internal Brokers.

Lest start with an example:

First of all we need to create `npm` project with:
```js
npm init
```

Then install `clusterws` with:
```js
npm i -save clusterws
```

We are going to do an example on one machine therefore we will create three files `server1.js`, `server2.js` and `server3.js`.

## `server1.js` - **Master Server**:
```js
const ClusterWS = require('clusterws')

const clusterws = new ClusterWS({
    port: 8001,
    worker: Worker,
    brokersPorts: [8002],
    // Scale configuration
    horizontalScaleOptions: {
        masterOptions: {
            port:  8000
        },
        brokersUrls: []
    }
})


function Worker() { 
    const wss = this.wss
    const server = this.server 
    wss.on('connection', (socket) => {})
}
```

We need to change `brokersPorts` and `port` for master process as we are going to ran few instances on one machine and each process should have unique port.

## `server2.js` - **Child Server**:

```js
const ClusterWS = require('clusterws')

const clusterws = new ClusterWS({
    port: 8003,
    worker: Worker,
    brokersPorts: [8004],
    // Scale configuration
    horizontalScaleOptions: {
        brokersUrls: ['ws://127.0.0.1:8000']
    }
})


function Worker() { 
    const wss = this.wss
    const server = this.server 
    wss.on('connection', (socket) => {})
}
```

## `server3.js` - **Child Server**:

```js
const ClusterWS = require('clusterws')

const clusterws = new ClusterWS({
    port: 8005,
    worker: Worker,
    brokersPorts: [8006],
    // Scale configuration
    horizontalScaleOptions: {
        brokersUrls: ['ws://127.0.0.1:8000']
    }
})


function Worker() { 
    const wss = this.wss
    const server = this.server 
    wss.on('connection', (socket) => {})
}
```

Now if you run this commands in each own terminal: 
```js
node server1.js

node server2.js

node server3.js
```

All of your servers will be connected together and if on user from one server ill be subscribed to the same channel as another user from another server they will be able to communicate between each other.

## Each server can be Master and Child at the same time

To support the concept we are going to make `server2.js` Master as well as `server1.js`:

## `server2.js` - **Master & Child Server**:
```js
const ClusterWS = require('clusterws')

const clusterws = new ClusterWS({
    port: 8003,
    worker: Worker,
    brokersPorts: [8004],
    // Scale configuration
    horizontalScaleOptions: {
        masterOptions: {
            port:  8010
        }
        brokersUrls: ['ws://127.0.0.1:8000']
    }
})

function Worker() { 
    const wss = this.wss
    const server = this.server 
    wss.on('connection', (socket) => {})
}
```

Note that we still have connection to our `server1.js`

Now we have opened a second Master server and we need to add connection to this second Master from all other server:

## `server1.js` - **Master & Child Server**:
```js
const ClusterWS = require('clusterws')

const clusterws = new ClusterWS({
    port: 8001,
    worker: Worker,
    brokersPorts: [8002],
    // Scale configuration
    horizontalScaleOptions: {
        masterOptions: {
            port:  8000
        },
        brokersUrls: ['ws://127.0.0.1:8010']
    }
})


function Worker() { 
    const wss = this.wss
    const server = this.server 
    wss.on('connection', (socket) => {})
}
```

## `server3.js` - **Child Server**:

```js
const ClusterWS = require('clusterws')

const clusterws = new ClusterWS({
    port: 8005,
    worker: Worker,
    brokersPorts: [8006],
    // Scale configuration
    horizontalScaleOptions: {
        brokersUrls: ['ws://127.0.0.1:8000', 'ws://127.0.0.1:8010']
    }
})


function Worker() { 
    const wss = this.wss
    const server = this.server 
    wss.on('connection', (socket) => {})
}
```

That is all for now if you restart your servers they will communicate to each other and divide load across two Master servers. 








