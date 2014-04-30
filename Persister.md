The Persister is a software component that is attached to a running cluster.  It will pretend to be a full node, but it does not accept client connections.  It's job is to receive bucket data and store it to disk as the cluster is being shutdown.  

When existing nodes are shutting down, they will attempt to offload their buckets of data to the remaining nodes.  Eventually the persister will be the only remaining node left.  Once it has stored all the data to disk, it will exit also.

When restoring from disk, you start up the cluster nodes, and then attach an [Injector](Injector). 