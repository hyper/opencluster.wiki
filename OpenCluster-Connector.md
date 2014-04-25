The OpenCluster Connector provides a layer on top of the cluster which allows you to seperate the clusters to different data centers.

It is commonly recommended that if you have multiple data centers for dissaster recovery, that you limit the cross-talk between components from different data centers.  The reason for this is often the added latency and potentially saturating data lines.

The base cluster does not have the capacity to prioritise or locallise nodes.  It treats all nodes in the cluster as equals.  Therefore it is recommended that seperate clusters are maintained in each data center, and use the OpenCluster Connector to keep them in sync.

The way this works is that clients do not connect directly to the cluster, but instead connect to the OpenCluster Connector.  It will synchronise the two clusters, in that 

## Drop-in compatability.

The OpenCluster connector uses the same protocol as the regular server nodes.  It mimics a server node exactly, and the client should be unable to tell the difference.  Therefore, a cluster can evolve from a small cluster, to a multi-data center group of clusters, without requiring any changes to the client code.

## Local-only data

If you have data you want to cache locally on the local cluster without it being synced to the data center, you simply connect directly to the cluster rather than the connector. 

## Saving and Restoring from disk.

If you must shutdown the entire cache (across all data centers) without losing data, by using the [Persister](Persister), you have several options.  If you have local-only data in the clusters, then you would have attach a Persister to each cluster and then shut down each node.   If your clusters are entirely in sync and do not have local data, then you only need to attach a Persister to one cluster, and close down the other clusters

When restoring from disk, you start up the cluster nodes, and then attach an [Injector](Injector) 
