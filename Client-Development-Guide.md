This document will list some guidelines on producing a client to communicate with the opencluster nodes.

The client library can many different types of implementations using the available building blocks that the cluster provides.

### Connecting and Authentication

If a server requires authentication, it needs to be included in the 'Hello' command.  

Generally, the client would follow the following pattern:

1. Client sends [command_hello](Binary-Protocol#command_hello) which includes the client authentication block.  If no authentication is required, an empty auth block will be ok.
2. Server responds with 
    * a [reply_ack](Binary-Protocol#reply_ack) if the authentication is successful.
    * a [reply_fail](Binary-Protocol#reply_fail) if the authentication is not.

### Getting list of Servers in the cluster.

The client library can connect to a single node, and direct all communcations to it, or it can connect to all nodes and communicate to the one that it knows holds the data it is concerned about. 

Whether or not the client opts to communicate through a limited set of nodes, or all nodes, the general process is the same.

| FROM CLIENT | DETAILS | FROM SERVER |
|-------------|---------|-------------|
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



### Clients connecting to all servers

A client has the option of connecting to one server and sending all data requests to that single server, which will route the request to the appropriate server that has the data.
Alternatively, the client can connect to all the servers directly and make the request directly to the server that it knows holds the data.  This method can be used in situations where absolute minimal latency is required.

#### How does the client know when a new server joins the cluster?

The client would maintain a map of hashmasks to keep track of which server controls which data (based on buckets).
When a new server joins the cluster, the buckets will start migrating to that new server, and the client would start getting notifications that buckets are moving from particular servers.  The client should then see holes in its map of hashmasks.  It will then need to make a request to one of hte servers (preferably the one that previously held the hashmask), asking what the server is that controls that bucket.   The client should then receive connect information.   When it connects to that server, it should start getting notifications of new buckets that server is receiving.  Otherwise, the client can make additional requests to fill holes in its hashmask mapping.

