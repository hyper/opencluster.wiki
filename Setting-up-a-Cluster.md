OpenCluster is designed to work efficently over a diverse range of deployment methods.  From a single server node, to a multi-server farm over multiple data centers.

### OpenCluster is Scalable.

OpenCluster is designed to be scalable.  Server nodes can be added to, and removed from the Cluster at any time.   Nodes can also be removed.  When new nodes are added, or existing ones are removed, the cluster is automatically re-balanced.

### Single-node clusters

OpenCluster will function with only a single node.  It will of course have no failover options, but can be useful for developers to test their solutions locally, or even for a service that will have the option to expand as usage increases.

### Two-node clusters

A common solution will be to have two nodes in the cluster.  This allows you some flexibility.   It is possible to run two nodes on a single machine, although this is not recommended for production environments where the failure of a single machine will bring down your entire cluster.

With two machines running a node in the cluster

### Multi-node clusters

OpenCluster allows you to add as many nodes as you want to the cluster.   There are some trade-offs with having a large number of nodes, and it is up to you to determine if that will suit your needs.   It is probably more common to have 1 to 4 nodes per data center.

### Multi-data center clusters.

The base OpenCluster product is not aware of data center seperations, it treats all nodes in the cluster as equal.  Equal performance, equal capacity, and equal network bandwidth and latency.  If you have nodes for a single cluster spread over different data centers, it will not differenciate between them.   If you have different data centers, we recommend that you use the [OpenCluster Connector](OpenCluster-Connector).  This will allow you to run seperate but identical clusters on each data center.  In this situation, the clients connect to the Connector instead of directly to the cluster, and the Connector co-ordinates synchronisation between the different back-end clusters.  The result is a single cluster that serves requests locally to each data center.

