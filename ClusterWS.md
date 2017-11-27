**Lightweight, fast and powerful** framework for building **horizontally & vertically scalable** WebSocket applications in Node.js. ClusterWS uses most lightweight, efficient & scalable WebSocket library [uWebSockets](https://github.com/uNetworking/uWebSockets).

To scale WebSocket vertically ClusterWS uses [Node.js Cluster Module](https://nodejs.org/api/cluster.html). 
> A single instance of Node.js runs in a single thread. To take advantage of multi-core systems, the user will sometimes want to launch a cluster of Node.js processes to handle the load.

ClusterWS uses Pub/Sub system to communicate between different processes and machines

**Important to notice that you will be able to send message between machines and processes only by using Pub/Sub system**.

Terminology: 
* **Worker** - single Node.js process
* **Broker** - worker which is responsible for communications inside of ClusterWS

## Guides

1. [[Installation & Configuration Basic Server ]]
