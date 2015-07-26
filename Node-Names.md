Each node is given a name in its conninfo file, and is used to identify it.  However, these names do not HAVE to be unique.   It would make the cluster slightly more difficult to manage, but it doesn't break anything is multiple nodes are in the cluster and given the same name.   

There are some quirks (or features) that need to be considered.

Each node is ACTUALLY identified by a unique hash that really should be unique.  Whenever the cluster is communicating to a particular node, it uses the hash, not the user displayable name.

Admin commands that are sent to a particular node name, will be actioned by all nodes with that name.  Therefore, you could use the name as a group-name rather than an identifier of a single node.
