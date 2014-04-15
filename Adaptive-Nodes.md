When a client queries a node for data that the node doesn't have (in other 
words, the client connected to the wrong node), should it 
tell the client that it needs to connect to the right server, or should it query 
the other server on the clients behalf.

A situation might be that the app server contains a cluster node, and therefore 
the app locally on that server, can connect to the node 
that is local to that server.

The app doesnt need to talk directly to 4 other cluster nodes, but instead the 
local node can do that for it.  Also, the local node 
might have a backup copy of the bucket and it can return the data instantly.

If the app needs to definately make sure that it has the very latest information 
in teh cluster, then the client would connect directly 
to each node in the cluster and that way it will definately be getting the 
latest information that the cluster has.

----

This means that we also might be able to have it so that the cluster maintains 
backup copies of data in different data centers, and 
keeping them in sync.  Although I think that makes things too complicated.  I 
think it would be much better to have a cluster-connector 
that actively ensures that the data centers are kept in sync.  The client nodes 
communicate with the connector, and the connector will 
send the data out to the other nodes, to ensure that things are not out of sync. 
 After an operation is complete, both clusters should 
have exactly the same data.

----

Since the server nodes themselves all need to maintain communications to all the 
other server nodes, if we make it so that every instance of the client nodes 
also needs to maintain socket connections to every server node in the cluster, 
that can result in a lot of connections.