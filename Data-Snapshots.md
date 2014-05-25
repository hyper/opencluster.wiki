Data Snapshots would be a slightly difficult thing to accomplish with a high degree of accuracy without some impact, but it can be done.

OpenCluster can generate snapshots while it is running with minimal impact to performance.

## How it works:

If a snapshot is triggered, a command [command_snapshot_control](Binary-Protocol#command_snapshot_control) will be sent to each server.

First, all cluster nodes will report that they are not currently migrate any buckets to other server.  They will block all future bucket migrations unto the snapshot is complete.

When the cluster is in a consistant state, it will block any future locks (optionally) and will wait until all exiting locks expire.

It will block the current data tree, and all future updates while the snapshot is being made will be put in a 'Pending' queue.   When querying data it will see the flag that indicates that it is perisisting a snapshot and will check the Pending queue first for the data, and if it is not in there, then it will check the main tree.

Even though internally it is storing the data differently temporarily, externally there should be no change to the system and it should behave as if it is not currently storing a snapshot.

## The Sequence

Each server node will:
* **Phase 1**
  * Node that received the request to initiate a snapshot will send a control message to all nodes indicating snapshot process should begin.  This message also includes some options such as whether to ignore locking synchronisation, or whether to shutdown after snapshot is complete.
  * All nodes will reply with ACK if they are able to initiate a snapshot.  If a node replies with a FAIL, it probably means the node is already in the process of shutting down
* **Phase 2**
  * Wait for all migrations to complete.
  * Wait for all Locks to clear (optional)
  * Send message to all other nodes indicating that it is ready to move to next phase.
  * Wait for all nodes to indicate that they are ready (process normal actions, but block Locks, optionally).
* **Phase 3**
  * Create a 'Pending' queue of changes, and store new updates in the pending queue.
  * Allow Locks to process again.
  * Store the data tree to disk (only primary buckets will be saved).
  * Announce that this node has has finished storing the first phase.
  * Wait for all nodes to announced they have finished writing the initial data tree dump
* **Phase 4**
  * If option is set to ignore Lock states, 
    * Immediately send message indicating readiness to move to the next phase.
  * Otherwise, 
    * Wait for all Locks to close, dont accept new ones.
    * Send message to all nodes saying that locks are closed.
    * Wait for all other nodes to announce they have finished waiting for locks to close.
* **Phase 5**
  * Stop receiving data updates.
  * Replay the data from the Pending queue into the data tree.
  * Allow data updates.
  * Allow Locks (if locks were disabled).
  * Store the pending data to the snapshot files.
  * Write to disk all the changes in the pending queue.
  * Send message to all nodes saying that snapshot process is complete.
  * Wait for all other nodes to announce their snapshot process is complete.
* **Phase 6**
  * If 'shutdown' flag was set, shutdown the node without storing buckets.


This should store to disk, on each server, a complete state of the cluster before it shutdown.

Locks would not be stored in the Pending queue.  When the cluster is restored, it should be assumed that there will be no Locks left over.
No Event information will be stored.  When the cluster restarts, clients will need to re-establish connections and recreate event subscriptions.

### Starting a cluster from a snapshot

When the cluster is started up, each node can be told to inject their data into the cluster.  While nodes are injecting, they do not accept client connections, or if it does it will not action data related commands from them.   Even though that node might not actually have that bucket, it will inject the data into the appropriate node that does have it, as if it was given to it by a client connection.

When each node has finished injecting data, it will announce that it has finished.  When all nodes have announced they are finished, the entire cluster will open up for normal usage.

### Alternate starting.

Alternatively, the files that were created during the persist can be copied to a single location and can be injected into an empty cluster using an [Injector](Injector) tool.  The injector will be able to push that data into either a node in the cluster, or to the Connector between clusters.  

### Snapshot and shutdown.

Optionally, the snapshot process will allow a snapshot to be created, and then it will shutdown the cluster.   


### Advantages

Advantages over a [Persister](Persister).

* The persister requires that the cluster be shutdown.  This method can create snapshots while the cluster is running, and can remain running.
* The files can be copied to a central location and backed up.

### Pitfalls.

* It becomes difficult to accomplish when data is split over multiple clusters using a [OpenCluster Connector](OpenCluster-Connector).  In that situation, a [Persister](Persister) would be a better option.
* Each node must have enough disk space to store the cluster data that it has in memory.  For systems that are designated as cluster only, they might be heavy in RAM and low in disk space (It is very possible to have a node with an 8gb hard drive, and 128gb of RAM).   If all the nodes do not have enough space, then a [Persister](Persister) would be a better option.
* Persisted snapshots should not be used to recover a single node.  This would be very problematic.   If a node needs to be removed from the cluster, its data would automatically migrate to other nodes in the cluster.  The data does not need to be stored or recovered.
* If any of the snapshot files get lost or damaged, the entire cluster loses integrity.  You can of course load in the data that you do have, but that would only really be suitable if you use the cluster as a cache that will simply reload any missing data from other sources such as databases or files.

### Snapshot file structure.

The data from the cluster is stored into the files using a very simple protocol.

#### Item Types

| ID (Hex) | Type       |
|----|------------------|
| 0  | Nop              | 
| 1  | Sequence packet  |
| 2  | Current Time     |
| 10 | Integer          |
| 11 | String           |
| 12 | Delete Item      |
| 20 | List Add String  |
| 21 | List Del String  |
| 30 | KeyValue         |
| 31 | Delete KeyValue  |

Notes:
* Some items add entries to the cluster and some remove entries.  This is because the snapshot is stored in two phases.  First it stores what is currently in the data trees, and while it is doing that, pending changes are kept in a queue.  When the initial save is complete, then the queued items are processed and stored to the snapshot, which might include deleting items from the cluster. 
* A sequence packet will be added every X number of items saved, so that if corruption of the file occurs, it can be used to find valid packets.
* The 'Current Time' type will store the unix time, so that when the snapshot is loaded, it can handle expires better. 


#### Datagram Structures

| Type | Name | Details |
|------|------|---------|
| Short Int | Item Type | Will indicate what kind of data is stored. |
| Long | Map Hash | The map hash of the data.  0 for KeyValues. |
| Long | Key Hash | |
| Long | Value Hash | |
| Long | Expires | |
[ Integer | Position | Only applicable for List entries. |
| Long | Value Length | |
| ...  | Value (of size Length) | |

Notes:
* The 'expires' field will be the time in seconds using unix time, so when the data is restored from snapshot, it will be able to ignore items which have expired.
* The 'value hash' can be used to verfiy the integrity of the data in the file.
* Some Item Types do not require all fields.  In those cases, the entry should be 0.  When reloading the snapshot, if it finds non-zero values in fields that should be zero, it will consider the snapshot file to be corrupt.
* When replacing a list item, first delete the one in that position, and then insert a new one in that position.



