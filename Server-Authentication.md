When servers need to connect and communicate with each other, they must provide an authentication method.  This is established by the first node that is started, and all new nodes that try to connect to it must have acceptable authentication.

When a server node connects to another node, it uses the [command_serverhello](Binary-Protocol#command_serverhello) command and provides a global [Connection String](Connection-String) which is a JSON structure, and an [Authentication Block](Authentication-Block), which is also a JSON structure.




### Questions

* **Should we allow clusters to be setup with no authentication?**
  * Maybe a compromise.  If no authentication is required, then no admin functionality from clients.
* **What should happen if a server node joins with different authentication than the others?**
  * Should it be blocked?



