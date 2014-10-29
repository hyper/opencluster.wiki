The servers use a binary protocol to communicate to each other.

```
This base protocol is for a TCP connection.

An additional UDP protocol may be implemented 
which wraps this protocol.
```

# Intro

The binary protocol is designed with performance in mind, but is still required to be flexible so that future changes to the protocol do not result in servers of different versions being unable to communicate with each other.

Therefore some strict rules regarding future changes is required.
* When a protocol command or reply is published, changes (including behavior) will not be made to those operations.
* If new functionality is required; new commands (and possibly replies) are required.  Do not make changes (or even expand) existing commands and replies.  Do not add new  replies to an existing command.
* If you want different data in a reply from an existing command, then you need to create a new command.  When a client submits a command, it expects the certain replies to be in a particular format, and should not receive something different.
* Communications are broken up into two steps.  A 'command' which could otherwise be called a request, and a 'Reply'.   A command should always result in a single reply. If a command should result in a number of logical pieces (such as retrieving a full map), then those pieces would be wrapped in a container within the reply.
* Payloads will never have a dynamic number of elements.   It can have dynamically sized strings, but it will never have an unspecified number of items.  For example, you cannot have a payload that specifies a count, and then that many strings.
* All integers are to be transmitted using network-byte-order.
* All strings are transmitted with a 4-byte int which indicates the length of the string, followed by
* the string data itself.  Strings are not null-terminated.

# The Header

All communications begin with a 12-byte header.

| Type        | Length  | Description                                         |
| ----------- | ------- |---------------------------------------------------- |
| Short Int   | 2 bytes |  Command Identifier                                 |
| Short Int   | 2 bytes |  Response Code (0 if not a reply)                   |
| Integer     | 4 bytes |  User specified ID                                  |
| Integer     | 4 bytes |  Length of the data following this header (if any)  |

# Summary of Commands

* All commands require a reply.
* A command can generate different replies as needed.
* A single 'command' will always return a single 'reply', although it may trigger further commands to come.

The commands are: 
Note: client developers only need to care about the commands marked with 'Y' in the (C) column.


| ID (in HEX)  | C | Description                                             |
|------|---|-----------------------------------------------------------------|
|      |   | **Handshake**                                                   |
| 0060 |   | [command_server_hello](#command_server_hello)                   |
| 0020 | Y | [command_capabilities](#command_capabilities)                   |
| 0030 | Y | [command_shutting_down](#command_shutting_down)                 |
| 0040 | Y | [command_goodbye](#command_goodbye)                             |
| 0050 | Y | [command_ping](#command_ping)                                   |
| 0070 | Y | [command_request_serverinfo](#command_request_serverinfo)       |
| 0080 | Y | [command_hashmask](#command_hashmask)                           |
|      |   | **Node Synchronisation**                                        |
| 0100 |   | [command_req_loadlevels](#command_req_loadlevels)               |
| 0110 |   | [command_accept_bucket](#command_accept_bucket)                 |
| 0120 |   | [command_control_bucket](#command_control_bucket)               |
| 0130 |   | [command_finalise_migration](#command_finalise_migration)       |
| 0140 |   | [command_promote_bucket](#command_promote_bucket)               |
| 0150 |   | [command_remove_bucket](#command_remove_bucket)                 |
|      |   | **Node Operations**                                             |
| 0200 | Y | [command_control](#command_control)                             |
| 0210 | Y | [command_snapshot_control](#command_snapshot_control)           |
|      |   | **Sync Operations**                                             |
| 3000 |   | [command_sync_int](#command_sync_int)                           |
| 3010 |   | [command_sync_string](#command_sync_string)                     |
| 3020 |   | [command_sync_list_insert](#command_sync_list_insert)           |
| 3030 |   | [command_sync_list_replace](#command_sync_list_replace)         |
| 3040 |   | [command_sync_list_delete](#command_sync_list_delete)           |
| 3050 |   | [command_sync_delete](#command_sync_delete)                     |
| 3060 |   | [command_sync_keyvalue](#command_sync_keyvalue)                 |
| 3080 |   | [command_sync_keyvalue_delete](#command_sync_keyvalue_delete)   | 
| 30A0 |   | [command_sync_unlock](#command_sync_unlock)                     |

```
Note: To promote performance on the server, CommandID's less than 0x1000 do not 
      require access to the clustered data.  CommandID's over 0x1000 internally 
      require pipeline locks and need to be done in sequence.  The sub-1000 
      commands do not, and can be handled without going through the more 
      expensive processing pipeline.
```

# RESULT CODES

When commands are given, the result code field in the header is zero.  When the operation is completed and a reply is given, the command code remains in the header, but the result code will specify the result of the action.  The payload for a given result code will always be the same.


| Code | Response                                                                  |
|------|---------------------------------------------------------------------------|
| 0001 | [response_tryelsewhere](#response_tryelsewhere)                           |
| 0002 | [response_unknown](#response_unknown)                                     |
| 0003 | [response_fail](#response_fail)                                           |
| 0010 | [response_ok](#response_ok)                                               |
| 0011 | [response_connect_info](#response_connect_info)                           |
| 0012 | [response_server_info](#response_server_info)                             |
| 0013 | [response_loadlevels](#response_loadlevels)                               |
| 0014 | [response_command_control](#response_command_control)                     |


# DATA PRIMITIVES

Different kinds of data can be stored in the cluster.  Several primitives are handled directly.  
In the event that these primitives are not enough, anything can be stored as a binary blob, which 
can be any kind of serialized object.  If you serialize using a portable object notation (such as 
POF, JSON, etc), you can put whatever complex objects that you want in there.

```
Hint:
These data types are also used for parameter passing in network operations.
```
    
| Type    | Bytes      | Storable | Details                                                                   |
|---------|------------|----------| ----------------------------------------------------|
| Short   |  2         | No       | A 16-bit integer, only used in command parameters.  |
| Integer |  4         | No       | A regular (32-bit) integer, signed.                 |
| Long    |  8         | Yes      | A long (64-bit) integer, signed.                    |
| String  |  4 + data  | Yes      | A variable length string (max 2gb). Integer is the length, followed by the data. |

	
# NAMED ITEMS

Values are identified by the maphash and keyhash.   The keyvalue (and also possibly mapvalue) needs to be stored seperately into the cache if you need that information clustered.

For example (using fake hashes for clarity, they are not normally this small), if you have a map of AccountName, and the key being an integer representing an AccountID, say the hash for AccountName happens to be F3C1, and the hash for an accountID of 1 is 45FA, 2 is 873A... etc.

When the client stores SET[F3C1, 45FA, "Bob Foroe"], it is not actually storing the key that the hash was generated from, but the hash of it.   If you need the key to be stored, you also store the key (which will also return the hash).

```
SET_KEY[1] = 45FA
SET_KEY[2] = 873A
```

This kind of thing is only needed if you are retreiving entire maps, rather than looking up a specific value (if you were looking up a specific value, you would know the keyvalue).  Additionally, if you subscribe to events, it might be better to use the keyvalue stored in the cluster, rather than storing it locally.

# Strings

When strings are mentioned in this document, we are specifically talking about a stream of data of a specified length.  These strings do not necesarily mean C strings (which are a stream of characters terminated by a NULL character).   Strings are defined by a 32-bit signed length, followed by a stream of characters of that length.

This means that the string values stored in a map/key can be a binary blob of data, such as an image file.  It does not have to be a textual string.
    
# Try Elsewhere

Every command could return a reply of [response_tryelsewhere](#response_tryelsewhere).  This is indicating that the server is going offline and the client needs to connect to a different server.  This reply is not going to be listed below for every message, but it can be received at any time.  The client needs to gracefully recover whenever this occurs.



# MESSAGE STRUCTURES.

***
### command_server_hello
This command is used by a server when it is connecting to another server.  It will include its own
connection string so that the cluster can publish it to clients and other servers. 

The second parameter is an authentication string.  This must be compatible with whatever 
authentication scheme the node is using, which is generally cluster-wide.

```
Code: 0x0060
```
Payload:
* string; [Connection String](Connection-String)
* string; [Server Authentication](Server-Authentication).

Replies:
* [response_ok](#response_ok); if the authentication was successful
* [response_fail](#response_fail); if the authentication failed, or any other fault.

***
### command_capabilities

This command is used to ensure that the other end knows certain commands.  By providing the commandID, the server will respond with an 'ack', or an 'unknown' depending on if it knows it or not.   This can be used to avoid using certain commands the server doesn't know how to handle.

No state of this operation will be made by the server.  It does not unlock capabilities, nor put the server in any sort of compatibility mode.   It is merely a way to determine if a server supports a particular command prior to actually attempting to perform that particular plan.

```
Code: 0x0020
```

Payload:
* short int - command

Replies:
* [response_ok](#response_ok); if the command is accepted.
* [response_fail](#response_fail); if the command is not known.


***
### command_shutting_down
This command is used by server to tell other nodes (server and client) that it is shutting down. 
* It does not contain any additional information, so it remains merely a header.
* When a node receives this command from another node, it will mark that node as shutting down and will not attempt to move buckets to it, will remove that node as a backup to any other buckets.
* It will also mark the node to not try and connect to it for a while (or at all?).
```
Code: 0x0030
```
Payload:
* none

Replies:
* [response_ok](#response_ok); there is no failure condition that will mean anything.

***
### command_goodbye
This command is used by servers or clients to indicate that the connection is about to be dropped. 
* It does not contain any additional information, so it remains merely a header.
* When a [response_goodbye_ack](#response_goodbye_ack) is received, the connection can be closed.
* The connection that **sent** the command_goodbye is expected to be the one that actually closes the socket.  But if it takes too long, the other node will likely close it anyway, but it will be cleaner if the caller closes the socket as soon as it receives the response_goodbye_ack.
* By the time this command is given, then the synchronisation should have already occured, and all data should have already been migrated.  If not, then it should fault as if the server disconnected prematurely.

```
Code: 0x0040
```
Payload:
* none

Replies:
* [response_ok](#response_ok); there is no failure condition that will mean anything.

***
### command_ping
This command is used to ensure that the server node is responding.  If no other data is sent, then the server will send a ping.
```
Code: 0x0050
```
Payload:
* none

Replies:
* [response_ok](#response_ok); there is no failure condition that will mean anything.

***
### command_request_serverinfo
This request asks the server to send server information for a particular hashmask.  It will return a [response_server_info](#response_server_info) with the information for the the primary and secondary servers that handle that hashmask. This is typically used by servers when they first connect to the cluster to get a full list of servers.
```
Code: 0x0070
```
Payload:
* long; hash to look up

Replies:
* [response_server_info](#response_server_info); there should not be a fail condition, otherwise the cluster would be broken.


***
### command_hashmask
Sent from a server node to all connected nodes, indicating an updated hashmask.   Server nodes would need to keep track of the hashmasks to know which server to talk to.
```
Code: 0x0080
```
Payload:
* long - mask
* long - hash
* integer - instance count (-1 = not hosted, 0 = primary, 1 or more = backup).

Replies:
* [response_ok](#response_ok)


***
### command_req_loadlevels
Asks a server for its loadlevels.  The information returned is used to determine if data should be re-balanced.  This command is only applicable for server nodes communicating with each other.
```
Code: 0x0100
```
Payload:
* none

Replies:
* [response_loadlevels](#response_loadlevels)


***
### command_accept_bucket
Tells a node start accepting data for a hashmask (essentially a bucket).
```
Code: 0x0110
```
Payload:
* long; mask
* long; hash (bucket)

Replies:
* [response_ok](#response_ok) - if it can accept a bucket
* [response_fail](#response_fail) - if it cannot accept a bucket.


***
### command_control_bucket
Used by a node that is switching control with the other node.  The level indicates what the target should be after this completes.  So if level is 0, then the target must currently be level 1.  If the level is 1, then the target must currently be level 0.

For this to succeed, the target node should already have this bucket in some capacity or another.

If the process for completing the control of a bucket failed, it could be due to invalid data, or a bucket split within the cluster.  The originating server should clear out the data involved in the migration (if it was migrating) and allow loadlevels to initiate the process again.  It can assume at this point that the target node has cleared its data of this bucket too if it was migrating.  If a server received a control command that was incompatible with its picture, then it will assume that it is correct still.  For example, if a node is master of a bucket, but another server tells it to become master, it will reply that the operation failed, but will continue being master of that bucket.   For good measure it will probably send out a message to the entire cluster telling it that it is the master of the cluster.

```
Code: 0x0120
```
Payload:
* long; mask
* long; hash (bucket)
* integer; level

Replies:
* [response_ok](#response_ok)
* [response_fail](#response_fail)


***
### command_finalise_migration
Used by a node that has migrated a bucket to another server.  When all the data has been migrated, this command will tell the other node that all data is migrated, and it is now either a primary or a backup, and the alternate node is X.
```
Code: 0x0130
```
Payload:
* long; mask
* long; hash (bucket)
* integer; level
* string; alternate data node, supplying the [Connection String](Connection-String) for that server (that was originally supplied by that server)

Replies:
* [response_ok](#response_ok)
* [response_fail](#response_fail)


***
### command_promote_bucket
Used by the master of a bucket, to promote a backup copy to be the master.
```
Code: 0x0140
```
Payload:
* long; mask
* long; hash (bucket)

Replies:
* [response_ok](#response_ok); if the bucket was promoted.
* [response_fail](#response_fail); if the server no longer has the bucket.



***
### command_remove_bucket
Used by the master of a bucket, to tell a backup copy that it is no longer needed and can be destroyed.  The backup copy should not have any subscriptions or anything, so it doesn't need any special information about where the master bucket is, although it should already know that from the HASHMASK updates.
```
Code: 0x0150
```
Payload:
* long; mask
* long; hash (bucket)

Replies:
* [response_ok](#response_ok); if the server had the bucket and has removed it.
* [response_fail](#response_fail); if the server no longer has the bucket.


***
### command_control

A client (if it has appropriate authentication) can tell the cluster to do certain operations.  These operations are fairly complex, so rather than creating a new command for each kind of operation, they will be encapsulated by this single one.   The command-block is a JSON structure will all the information required.

This is a client initiated command, but the server may need to relay it to other nodes.   When a control command is received by a node from another server, it does not relay it to other nodes.  When it receives it from a client, it may need to.

[List of admin commands](Admin-Commands) 

```
Code: 0x0200
```

Payload:
* string - authentication info.
* string - [command block](Command-Block)

Replies: 
* [response_command_control](#response_command_control)
* [response_fail](#response_fail); if authentication failed.


***
### command_snapshot_control
A snapshot is triggered using a single [command_control](#command_control) to one of the nodes, but these commands are sent around to all the different nodes when they move to the different phases.   This means that when a node moves to a new phase in the snapshot process, it sends one of these commands to every single other server node in the cluster.
This command is used by the server nodes to control the snapshot creation process.
See [Data-Snapshots](Data-Snapshots)

If the snapshot process is unable to continue for any reason (could be out of disk space, etc), it should return a fail.  The node should also return a fail to any other nodes that ask and the snapshot should be aborted.

If there are any nodes that do not have enough disk space to store their part of the cluster, those nodes should be shutdown prior to the snapshot so that the data it holds can be snapshotted from nodes that do have enough disk space.

```
Code: 0x0210
```

Payload: 
* long - phase

Replies:
* [response_ok](#response_ok);
* [response_fail](#response_fail); if the server is going offline for any reason, which it shouldn't be during a snapshot process.  If any node returns this, the snapshot process should really abort.


***
### command_sync_int

Sync an integer (64-bit) key/value, overwriting if it exists.

```
Code: 0x3000
```

Payload:
* long; map hash
* long; key hash
* integer; expires (in seconds from now, 0 means it never expires)
* long; value (to be stored).

Replies:
* [response_ok](#response_ok); if this node is accepting data for this bucket.
* [response_fail](#response_fail); if unable to store the data for some reason.

***
### command_sync_string

Sync a string key/value, overwriting if it exists.

````
Code: 0x3010
```

Payload:
* long; map hash
* long; key hash
* integer; expires (in seconds from now, 0 means it never expires)
* string; value (to be stored).

Replies:
* [response_ok](#response_ok); if this node is accepting data for this bucket.
* [response_fail](#response_fail); if unable to store the data for some reason.

***
### command_sync_list_insert

Insert a string into the list at a particular position.  Existing entries after this one will need to be moved down.

The Expiry specified, is for the entire list, not just for the entry that is being inserted.

````
Code: 0x3020
```

Payload:
* long; map hash
* long; key hash
* integer; expires (in seconds from now, 0 means it never expires)
* integer; position (absolute)
* string; value (to be stored).

Replies:
* [response_ok](#response_ok); if this node is accepting data for this bucket.
* [response_fail](#response_fail); if unable to store the data for some reason.

***
### command_sync_delete

Delete a key/value entry.

```
Code: 0x3050
```

Payload:
* long; map hash
* long; key hash

Returns:
* [response_ok](#response_ok); if this node is accepting data for this bucket.
* [response_fail](#response_fail); if unable to process for any reason.

***
### command_sync_keyvalue

Add or update a KeyValue.

```
Code: 0x3060
```

Payload:
* long; hash
* int; expires
* string; keyvalue

Returns:
* [response_ok](#response_ok); if this node is accepting data for this bucket.
* [response_fail](#response_fail); if unable to process for any reason.

***
### command_sync_keyvalue_delete

Delete a Keyvalue entry.

```
Code: 0x3080
```

Payload:
* long; hash

Returns:
* [response_ok](#response_ok); if this node is accepting data for this bucket.
* [response_fail](#response_fail); if unable to process for any reason.

***
### command_sync_lock

Sync a lock that is previously set.  Includes the key to unlock it.

```
Code: 0x3090
```

Payload:
* long; hash
* long; code

Returns:
* [response_ok](#response_ok); if this node is accepting data for this bucket.
* [response_fail](#response_fail); if unable to process for any reason.

***
### command_sync_unlock

Release a lock that currently exists.

```
Code: 0x30A0
```

Payload:
* long; hash

Returns:
* [response_ok](#response_ok); if this node is accepting data for this bucket.
* [response_fail](#response_fail); if unable to process for any reason.





***
***
***

# Replies

***
### response_tryelsewhere
This reply is returned when the server is unable to respond with the data requested. 
This can be because the server is leaving the cluster.

This is a special response code, and can be returned from ANY command, even though it is not specifically specified.  When a node receives this command, it should not bother to try making any additional commands to this server.  It can attempt to clean up things... such as releasing locks, etc, but that is not necessary.  The cluster will rebalance, and the locks will move to alternate servers in the cluster, if it is able to.

It contains the information of a different server to try.  If the server string is empty, then it means this node is the last node in the cluster, and it is disconnecting, which means that all the data in the cluster, and all the meta state will probably be lost unless it is snapshotted or persisted at shutdown.

```
Code: 0x0001
```

Payload:
* string - server to use

***
### response_unknown 
This reply is returned when the command was not known on the server.  If the 
client is using a newer protocol that has newer commands, and it sends one to a 
server that doesn't understand it, the server will send this reply.  The client 
library will need to be smart enough to handle these capabilities correctly.

This is only to be used as a reply.  There should be no such thing as a 'reply' 
that is not known.

```
Code: 0x0002
```

Payload:
* none


***
### response_fail
General fail.
```
Code: 0x0003
```
Payload:
* none


***
### response_ok
General acknowlege response.
```
Code: 0x0010
```
Payload:
* none


***
### response_connect_info
Returned to a [command_server_hello](#command_server_hello) if the authentication is successful.

This reply includes a connection string, this is because the connecting server may only have limited connection information for this server, this string should be a complete connection block for the server, and the existing details should be replaced by this more accurate connection block.  It is not expected that the connection would be dropped and new connection made based on this string.   The client may cache these details though for future connections if that is how it is implemented.

```
Code: 0x0011
```
Payload:
* string; [Connection String](Connection-String)

***
### response_server_info
The information about the primary and secondary servers that handle the requested hashmask.
```
Code: 0x0012
```
Payload:
* long; mask
* long; hash
* string; primary server, see [Connection-String](Connection-String) 
* string; secondary server, see [Connection-String](Connection-String) 


***
### response_loadlevels
Reply with the nodes current load levels.  This is used to determine if the data in the cluster needs to be balanced.
```
Code: 0x0013
```
Payload:
* integer; number of primary buckets
* integer; number of backup buckets
* integer; transfer states (0 = not currently transferring a bucket, 1 = currently transferring a bucket).


***
### response_command_control
JSON reply from the command control request.
```
Code: 0x0014
```

Payload: 
* string - reply (JSON Structure specific to the command)


