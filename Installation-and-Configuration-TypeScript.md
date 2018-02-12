#### [JavaScript](https://github.com/ClusterWS/ClusterWS/wiki/Installation-and-Configuration) | TypeScript

### Prerequisites
Make sure that you have `package.json`, if not then generate `npm` project with:
```js
npm init
```

Install typings for `Node` and `uWS`:
```js
npm install --save @types/node @types/uws
```

### Installation 
To install **ClusterWS** run: 
```js
npm install --save clusterws
```

### Server Configuration
**ClusterWS** supports regular `http` as well as secure `https` connection, you can find out about `https` in the `Add SSL (HTTPS)` block farther below.

To start developing your server you will need to create your main server file which usually called as `server.js` with (explanation is in comments):
```ts
import { Server } from 'http'
import ClusterWS, { WSServer, Socket } from 'clusterws'

const clusterws: ClusterWS = new ClusterWS({
    worker: Worker
    // All other configurations are at the bottom of the document
})

function Worker(): void {
    // Get websocket server
    const wss: WSServer = this.wss
    // Get http/https server
    const server: Server = this.server
    
    // Listen on connections to websocket server
    wss.on('connection', (socket: Socket) => {})
}
```

You also may want to add library/framework to handle REST requests like `Express`, `Koa`, `Restify`, `...`.  You can do it like that (explanation is in comments):
```ts
import { Server } from 'http'
import ClusterWS, { WSServer, Socket } from 'clusterws'

// Import your library/framework
import * as express from 'express'
import { NextFunction, Request, Response} from 'express'

const clusterws: ClusterWS = new ClusterWS({
    worker: Worker
})

function Worker(): void {
    const wss: WSServer = this.wss
    const server: Server = this.server

    // Use your library/framework as you usually do
    const app: express.Application = express()
    app.get('/home', (req: Request, res: Response, next: NextFunction) => {})

    // Connect ClusterWS http and yout library/framework 
    server.on('request', app)

    // Listen on connections to websocket server
    wss.on('connection', (socket: Socket) => { })
}
```
***Note:** do not forget to install typings for your library/framework.*

That is all that you have to do to create **ClusterWS** server. Now you can compile server to js and run it with
```js
node server.js
```
If u see blue letters in the console it means that everything is working fine.

### Add SSL (HTTPS)
To enable secure `ssl (https)` connection you just have to add `tlsOptions` to your configurations and change import from http to https (explanation is in comments):
```ts
import { Server } from 'https'
import ClusterWS, { WSServer, Socket } from 'clusterws'
import * as express from 'express'
import { NextFunction, Request, Response} from 'express'

// Import fs to read certificates
import * as fs from 'fs'

const clusterws: ClusterWS  = new ClusterWS({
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

***Note:** when you enable `tlsOptions` don't forget to change url in the client side code from `ws://` to `wss://`. Otherwise, you won't be able to connect to the secure server.*

### ClusterWS Available Configurations
* **port:** `{number}` port on which server will listen (default `80` or `443`).
* **worker:**  `{function}` which will scale across workers (must be provided).
* **workers:** `{number}` amount of workers/processes to create (default is `1`).
* **brokers:** `{number}` amount of broker/processes to create (default is `1`).
* **restartWorkerOnFail:** `{boolean}` if u want to restart worker/process on fails (default `false`).
* **brokersPorts:** `{number[]}` ports of the brokers server, don't change if you dont know why, will atomatically asign from 9340++ amount of brokers(default `[9340, ...]`).
* **pingInterval:** `{number}` how often ping will be send to the client (default `20000`).
* **useBinary:** `{boolean}` will send all messages in binary, automatically enables on the client if server is true (default `false`).
* **tlsOptions:** `{object}` enables `ssl (https)` options are the same as in node js https (optional).
   * **key:** `{string}` certificate (optional).
   * **cert:** `{string}` certificate (optional).
   * **ca:** `{string}` certificate (optional).
   * **pfx:** `{string}` certificate (optional).
   * **passphrase:** `{string}` certificate (optional).
* **horizontalScaleOptions:** `{object}` will connect to the master, or create master server (optional).
   * **masterOptions:** `{object}` configs for master process, only if you want to make this process master (optional).
       * **port** `{number}` the port to which scaler process will be assigned and to which all other servers will need to connect (must be provided).
       *  **tlsOptions:** `{object}` enables `ssl` on socket options are the same as in node js https (optional).
           * **key:** `{string}` certificate (optional).
           * **cert:** `{string}` certificate (optional).
           * **ca:** `{string}` certificate (optional).
           * **pfx:** `{string}` certificate (optional).
           * **passphrase:** `{string}` certificate (optional).
   * **brokersUrls:** `{string[]}` array of string with socket urls for masters server with ports (must be provided).
   * **key:** `{string}` set this key to all your server servers will be tested agains this key to disconnect all unauthorized connections (optional).

For more information about machine scale read [[Machine Scale]] guide.