The OpenCluster Connector provides a layer on top of the cluster which allows you to seperate the clusters to different data centers.

It is commonly recommended that if you have multiple data centers for dissaster recovery, that you limit the cross-talk between components from different data centers.  The reason for this is often the added latency and potentially saturating data lines.  Also, it ensures that your services are more likely to remain functioning after the loss of a data center if there is minimal dependancies on each other.

The base cluster does not have the capacity to prioritise or locallise nodes.  It treats all nodes in the cluster as equals.  Therefore it is recommended that seperate clusters are maintained in each data center, and use the OpenCluster Connector to keep them in sync.

The way this works is that in each data-centre, you have an OpenCluster Connector which communicates with its local cluster.  Clients do not connect directly to the cluster, but instead connect to the OpenCluster Connector.  When a client updates data in the cluster, it will be sent to its local connector, which updates the data in the local cache, and also updates the other Connector in the other data-centre.  



## Drop-in compatability.

The OpenCluster connector uses the same protocol as the regular server nodes.  It mimics a server node exactly, and the client should be unable to tell the difference.  Therefore, a cluster can evolve from a small cluster, to a multi-data center group of clusters, without requiring any changes to the client code.


## The Change Token (alternative).

To improve performance, and to ensure that split brain issues dont occur, a token will be moved back and forth between the connectors.  When a connector holds this token, it has an improved access path to make changes.  With certain operations, it considers the token as an already established lock.  The connector that has the token will make the change instantly to its local cluster, and then send the updates to the other connectors. Expecting a response indicating successful sync.


If another connector requires to make a change, it requests the token.  The other connector will relinquish the token (this is the same as requesting a lock).  That connector can make changes until the other connector needs to make a change and asks for the token back.

If the connectors lose connection, the one that currently holds the token would be considered to be the master.  If it actually died and is unrecoverable, the one that didnt have the token, will create a new (temporary) token.  If the old master connects back, the one with the oldest shared token is considered the master when the data changes are merged.   

When the connectors are in disconnected mode, they need to log all the changes they receive during that operation.   Eventually it would be determined what the best course of action would be and the connectors would be brought back in sync.

If a completely blank connector is added to the connector network, then all the data would need to be synced.


## Potential Synchronisation Issues

Since there will be more than one cluster, that needs to be kept in sync, extra care will need to be taken for sensitive items.  This will probably require [Cluster Locks](Cluster-Locks) to ensure that multiple data items are not modified in both data centres at the same time.  If you are generally updating multiple entries and problems would occur if another process is also modifying those items, a cluster lock is recommended.

As an example, lets say that Client A on data center AA wants to update 20 values.   While it is the middle of updating those values (so it has updated only 5 so far), client B on the other data center BB starts updating those same 20 values.   Client B is a lot quicker than A, and finishes updating those values before A has finished.  You end up with a situation where some of those 20 values were last updated by A and some were last updated by B.  If your application is sensitive to this situation, then you should use a cluster-lock before updating any of the values.   So then when A gets the cluster lock, B must wait until A is finished, before it can begin updating those values.  Of course, it is even better if you design your system so that cluster locks are not necessary.


## Local-only data

If you have data you want to cache locally on the local cluster without it being synced to the data center, you simply connect directly to the cluster rather than the connector. 

## Saving and Restoring from disk.

If you must shutdown the entire cache (across all data centers) without losing data, by using the [Persister](Persister), you have several options.  If you have local-only data in the clusters, then you would have attach a Persister to each cluster and then shut down each node.   If your clusters are entirely in sync and do not have local data, then you only need to attach a Persister to one cluster, and close down the other clusters

When restoring from disk, you start up the cluster nodes, and then attach an [Injector](Injector) 


## Connector Data Protocol

The [Connector's communicate](Connector-Protocol) over a similar but different protocol than the cluster itself.  This is because there are a number of extra operations that are required for the connectors to remain cohesion, but also, we need to make sure that a connector is not connecting to a cluster directly instead of another connector.


## Losing a connection.

If a connection is lost between the Connector's they do some negotiating when the connection is re-established to determine which has the most valid data.  It does this primarily by looking at the token chain to find the most recent token that they both agree on.  Whichever one actually owned that token is then considered the primary.  The non-primary ones will clear out any data that was stored using now invalid tokens, and the master will send the changes that occurred on it since the split.  This means that data generated on the split nodes will be lost.

If the connection is only lost momentarily.


## What if the master connector is lost?

If the master connection is lost and we want to continue running on the backup, how can we do that without data loss in all situations?  I dont think it is possible.
