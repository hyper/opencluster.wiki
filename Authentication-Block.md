
The authentication block is a JSON structure that is used by clients and server nodes to perform certain operations.

Some cluster might require that each server have a private key, and only clients and other server nodes that have the public key, can connect to it.  This would be difficult to maintain on a large cluster.

Some clusters might have a single private key controlled by a master node, and all other server nodes and clients must use a public key.

For simplicity, some might simply require plain passwords.

All this information, and all permutations of it, will need to fit in a JSON structure that the server and clients can understand.

Some potential example authentication blocks.

**Simple private and public key, what would be stored on the server**
```
{ 
  "PrivateKeyFile":"/etc/opencluster/private-key", 
  "PublicKeyFile":"/etc/opencluster/public-key" 
}
```

**Client would just need the public key**
*Contents of public key in this example have been trimmed merely to fit in this document*
```
{ "PublicKey":"ssh-rsa AAAAB3Nza...trCrMwZeA/99KL" }
```

**Server config, with admin credentials**
If the client has the appropriate credentials, then they can perform certain administrative functions on the cluster.   In this example, all clients that want to perform admin functions, like triggering a [snapshot](Data-Snapshots), would need to know that public key.
```
{ 
  "PrivateKeyFile":"/etc/opencluster/private-key", 
  "PublicKeyFile":"/etc/opencluster/public-key" 
  "Admin": {
    "PrivateKeyFile":"/etc/opencluster/admin-private-key", 
    "PublicKeyFile":"/etc/opencluster/admin-public-key" 
  }
}
```
