**ClusterWS** supports Horizontal Scaling out of the box. You just need to make proper configuration to enable scaling.

*The main concept of Horizontal Scaling is that each of your servers can be `Master Server` and all of your servers should be `Child Server`.*

**Master Server** - The server responsible for delivering messages across all of your child servers (all of your child servers should be connected to all master servers)

**Child Server** - The server which connects to the Master Server and responsible for receiving messages and passing it the the internal Brokers.

Lest start with an example:



