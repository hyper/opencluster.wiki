When servers need to connect and communicate with each other, they must provide an authentication method.  This is established by the first node that is started, and all new nodes that try to connect to it must have acceptable authentication.

When a server node connects to another node, it uses the [command_serverhello](Binary-Protocol#command_serverhello) command and provides a global [Connection String](Connection-String) which is a JSON structure, and an Authentication Block, which is also a JSON structure.



