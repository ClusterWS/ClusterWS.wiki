#### [JavaScript](https://github.com/ClusterWS/ClusterWS/wiki/Installation-and-Configuration) | TypeScript

**Page Content:** 
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Server Configuration](#server-configuration)
- [Add REST Library](#add-rest-library)
- [Run Simple ClusterWS Server](#run-simple-clusterws-server)
- [Add SSL (HTTPS)](#add-ssl-https)
- [ClusterWS Available Configurations](#clusterws-available-configurations)

### Prerequisites
Make sure that you have `package.json`, if not then generate `npm` project with:
```js
npm init
```

Install typings for `Node`:
```js
npm i --save @types/node
```

### Installation 
To install **ClusterWS** run: 
```js
npm i --save clusterws
```

### Server Configuration
**ClusterWS** supports regular `http` as well as secure `https` connection, you can find out about `https` in the `Add SSL (HTTPS)` section.

To start developing your server you will need to create your main server file which usually called `server.ts` with
```ts
import { Server } from 'http'
import ClusterWS, { Configurations, WSServer, Socket } from 'clusterws'

// Configure ClusterWS
const configurations: Configurations = {
    worker: Worker // Worker function must be provided
    // All other configurations are at the bottom of the document
}
const clusterws: ClusterWS = new ClusterWS(configurations)

// Worker function with all your server logic
function Worker(): void {
    // Get websocket server
    const wss: WSServer = this.wss
    // Get http/https server
    const server: Server = this.server
    
    // Listen on connections to websocket server
    wss.on('connection', (socket: Socket): void => {})
}
```

### Add REST Library
You also may want to add library/framework to handle REST requests like `Express`, `Koa`, `Restify`, `...`.  You can do it like that:
* First install the library with:
```js
npm i --save express  @types/express // express is just an example
```
* Then add it to **ClusterWS**:
```ts
import { Server } from 'http'
import ClusterWS, {Configurations, WSServer, Socket } from 'clusterws'

// Import your library/framework
import * as express from 'express'
import { NextFunction, Request, Response} from 'express'

// Configure ClusterWS
const configurations: Configurations = {
    worker: Worker
}
const clusterws: ClusterWS = new ClusterWS(configurations)

function Worker(): void {
    const wss: WSServer = this.wss
    const server: Server = this.server

    // Use your library/framework as you usually do
    const app: express.Application = express()
    app.get('/home', (req: Request, res: Response, next: NextFunction): void => {})

    // Connect ClusterWS and your library/framework 
    server.on('request', app)

    // Listen on connections to websocket server
    wss.on('connection', (socket: Socket): void => { })
}
```

### Run Simple ClusterWS Server
That is all that you have to do to create **ClusterWS** server. Now you can compile server to js and run it with:
```js
// Compile your typescript to js
tsc server.ts 

// Run your Node.js server
node server.js
```
If u see blue letters in the console it means that everything is working fine.

### Add SSL (HTTPS)
To enable secure `ssl (https)` connection you have to add `tlsOptions` to your configurations like that:
```ts
// Change http to https
import { Server } from 'https'
import ClusterWS, {Configurations, WSServer, Socket } from 'clusterws'
import * as express from 'express'
import { NextFunction, Request, Response} from 'express'

// Import fs to read certificates
import * as fs from 'fs'

const configurations: Configurations = {
     worker: Worker
    // This will enable ssl
    tlsOptions: {
       // You can pass the same options as in node js https guide:
       // https://nodejs.org/api/https.html
       // example:
       key: fs.readFileSync('./path-to-your-ssl/server-key.pem'),
       cert: fs.readFileSync('./path-to-your-ssl/server-cert.pem'),
    }
}
const clusterws: ClusterWS = new ClusterWS(configurations)
```
***Note:** when you enable `tlsOptions` don't forget to change URL on the client side code from `ws://` to `wss://`. Otherwise, you won't be able to connect to the WebSocket server.*

### ClusterWS Available Configurations
* **port:** `{number}` port on which master server will listen to (default `80` or `443`).
* **host:** `{string}` IP of the host (default `0.0.0.0` or `::`) (test option). 
* **worker:**  `{function}` function which will scale across different workers (must be provided).
* **workers:** `{number}` amount of worker processes to create (default is `1`).
* **brokers:** `{number}` amount of broker processes to create (default is `1`).
* **brokersPorts:** `{number[]}` array of ports for brokers, should be the same length as number of `brokers` (default `[9340, 9341, ...]` will auto asign depends on `brokers` number).
* **restartWorkerOnFail:** `{boolean}` if u want to restart worker & broker process on fails (default `false`).
* **pingInterval:** `{number}` how often ping will be send to the client (default `20000`).
* **useBinary:** `{boolean}` if true will send messages in binary, automatically enables on the client if server is true (default `false`).
* **tlsOptions:** `{object}` enables `ssl (https) conection`, options are the same as in Node.js (optional).
   * **key:** `{string}` certificate (optional).
   * **cert:** `{string}` certificate (optional).
   * **ca:** `{string}` certificate (optional).
   * **pfx:** `{string}` certificate (optional).
   * **passphrase:** `{string}` certificate (optional).
* **encodeDecodeEngine:** `{object}` allow to implement custom encode decode system for your messages (optional).
   * **encode:** `{function}` function which gets `message` as param and must return message back (after encoding).
   * **decode:** `{function}` function which gets `message` as param and must return message back (after decoding).
* **horizontalScaleOptions:** `{object}` options to scale across different machines (optional).
   * **masterOptions:** `{object}` options if you want to make the current server as one of the masters (optional).
       * **port** `{number}` port to current server `Scaler` process to which all other servers will need to connect (must be provided).
       *  **tlsOptions:** `{object}` enables `ssl` on  current server `Scaler` process, options are the same as in Node.js (optional).
           * **key:** `{string}` certificate (optional).
           * **cert:** `{string}` certificate (optional).
           * **ca:** `{string}` certificate (optional).
           * **pfx:** `{string}` certificate (optional).
           * **passphrase:** `{string}` certificate (optional).
   * **brokersUrls:** `{string[]}` array of urls to all `Scaler` processes on all servers, exclude url to the current server `Scaler` process if you have one (must be provided).
   * **key:** `{string}` set this key to all your servers, servers will be tested agains this key to disconnect all unauthorized connections (optional).

For more information about `horizontalScaleOptions` read [[Horizontal (Machine) Scale]] guide.