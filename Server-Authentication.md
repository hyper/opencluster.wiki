When servers need to connect and communicate with each other, they must provide an authentication method.  This is established by the first node that is started, and all new nodes that try to connect to it must have acceptable authentication.

When a server node connects to another node, it uses the [command_serverhello](Binary-Protocol#command_serverhello) command and provides a global [Connection String](Connection-String) which is a JSON structure, and an [Authentication Block](Authentication-Block), which is also a JSON structure.

Should probably take teh structure
```
{ "ServerAuth":"123abc" }
```

This would provide a very simple password based connection authentication.

We could probably add features at a later date that encrypts all communications between server nodes using a symetric cypher based on the authentication password.

Might even make it configurable to use different sized symetric keys.  This will allow for less padding required.


### Questions

* **Should we allow clusters to be setup with no authentication?**
  * Maybe a compromise.  If no authentication is required, then no admin functionality from clients.
* **What should happen if a server node joins with different authentication than the others?**
  * Should it be blocked?
* **Where should the authentication block come from?**
  * A file, included as a command line parameter on startup?
  * Or included in the conn_info?   The conn_info is more designed for clients, than servers.
  * The authentication block should probably be seperate.


