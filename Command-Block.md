Command-Block

The command block is a JSON structure which provides management commands to the cluster.   

Part of the reason why this information is kept in a JSON structure in a single command, is for the possibility that we allow plugins to be installed on the server that perform operations that are not integrated into the primary protocol.

### Example of typical usage.

*  **Statistics** - Client connects to the cluster and requests some statistics.  The result will be a JSON structure that the client can then use.
*  **Initiating [Snapshots](Data-Snapshots)** - A crontab can trigger a tool to connect to the cluster and trigger a snapshot to be generated.
*  