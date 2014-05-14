Security

Although possible, it is recommended that connections to the cluster are controlled by rules on the network, so that only authorised connections can be made.  However, there are some additional security measures that are in place to keep things managed.

```
NOTE: The connection between server and clients is not encrypted. 
```

## Server node authentication

When a server node is started, it is given an authentication block.  THis block describes the security method and details for connecting to other nodes on the cluster.  The authentication block must match what the other servers in the cluster has, or a connection would not be able to be established.   The authentication block is never sent directly to the other nodes, but instead, phrases are passed back and forth and each decodes it using the authentication block that they have.  The server authentication 
block file, also describes the authentication needed by clients (which may also mean no authentication).

## Client authentication

