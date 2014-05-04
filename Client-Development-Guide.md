
This document will list some guidelines on producing a client to communicate with the opencluster nodes.

The client library can many different types of implementations using the available building blocks that the cluster provides.

### Connecting

The client library can connect to a single node, and direct all communcations to it, or it can connect to all nodes and communicate to the one that it knows holds the data it is concerned about. 

Whether or not the client opts to communicate through a limited set of nodes, or all nodes, the general process is the same.

Generally, the client would follow the following pattern:

| FROM CLIENT | DETAILS | FROM SERVER |
|-------------|---------|-------------|
| [command_hello](Binary-Protocol#command_hello)                     | client sends 'hello' after connecting on the tcp port |  |
|                                                                    | server responds with an acknowlegement                | [reply_ack](Binary-Protocol#reply_ack) |
| [command_request_servers](Binary-Protocol#command_request_servers) | client asks for a list of other servers in the cluster that it can connect to | |
|                                                                    | server responds with an acknowlegement | reply_ack |
| | server sends server info for node #1 | [command_server_info](Binary-Protocol#command_server_info) |
| reply_ack | client responds with an acknowlegement | |
| | server sends server info for node #3 | command_server_info |
| reply_ack | client responds with an acknowlegement | |
| | server sends server info for node #4 | command_server_info |
| reply_ack | client responds with an acknowlegement | |



### Storing data in the cluster.

Data is identified in the cluster by a Map, and a Key.  In a simple hashmap implementation, you generally have Key/Value pairs.  In this implementation, think of each Map as a seperate hashmap.

Internally, the Map and Key is actually represented by a hash, rather than the actual real Map and Key data.  A map called "CustomerDetails" would actually be represented by a 64-bit number instead.   To store the actual MapValue or KeyValue data in the cluster, the client will need to store that specifically.   This information would only be useful if the client is pulling down entire contents of Maps, uses [Clustered Processing](Clustered-Processing), or subscribes to an event on an item and doesnt store the key data locally.





| FROM CLIENT | DETAILS | FROM SERVER |
|-------------|---------|-------------|


