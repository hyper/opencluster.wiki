Client nodes can subscribe to certain keys, and will be notified when those keys have changed.

Clients generally have two models of connection, The more common method is where the client can connect to a single node, and all requests get sent through that node.  A more advanced method is where it connects to all the nodes, for a slightly faster response time.

Because clients can connect to multiple servers, we need to make sure they can have their events follow the buckets if they move around the cluster.   Normally we want the cluster to be stable and not migrate data around unless new nodes are added to the system.

When a client wants to subscribe to a key, it will send that message to a particular server (it will choose, based on its method).   If the bucket moves, the client can make a choice to subscribe on the new node, and unsubscribe on the old one.

The server node, will keep track of that subscription and keep it as long as the client is connected.  If the client loses connection, it will need to re-subscribe to the keys that it is interested in.

If the server doesn't actually have the data that the client is subscribing to, it will subscribe to the node that really does have the data.   It will subscribe just like a client does.

When data changes on the cluster, the client will be notified that the key has changed, but does not actually return the actual data.  The client implementation will decide if it wants to retreive the actual data as a regular GET request.

This allows a little bit of flexibility.   The client may prefer to connect directly to the server node for the data, but is happy leaving all the events on a single server.   Also, the client may not care what the actual data is, but knowing that it changed is enough to trigger some broader action.


## Questions
1. Should we subscribe to maps only, rather than individual keys within maps?   I can't think of any instance where I want to subscribe to individual keys.  If the client actually does only want individual keys, it can handle that client-side, by filtering out the ones it wants or doesn't want.
2. When a client subscribes to get events for a map, maybe it can have the option of receiving events for all the items already in the map.
    