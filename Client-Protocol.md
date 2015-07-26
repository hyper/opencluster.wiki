The client uses a binary protocol to communicate with the server.

```
This base protocol is for a TCP connection.

An additional UDP protocol may be implemented 
which wraps this protocol.
```

# Intro

The binary protocol is designed with performance in mind, but is still required to be flexible so that future changes to the protocol do not result in clients and servers of different versions being unable to communicate with each other.

Therefore some strict rules regarding future changes is required.
* When a protocol command or reply is published, changes (including behavior) will not be made to those operations.
* If new functionality is required; new commands (and possibly replies) are required.  Do not make changes (or even expand) existing commands and replies.  Do not add new  replies to an existing command.
* If you want different data in a reply from an existing command, then you need to create a new command.  When a client submits a command, it expects the certain replies to be in a particular format, and should not receive something different.
* Communications are broken up into two steps.  A 'command' which could otherwise be called a request, and a 'Reply'.   A command should always result in a single reply. If a command should result in a number of logical pieces (such as retrieving a full map), then those pieces would be wrapped in a container within the reply, or be delivered as multiple unsolicited commands seperate to the reply.
* Payloads will never have a dynamic number of elements.   It can have dynamically sized strings, but it will never have an unspecified number of items.  For example, you cannot have a payload that specifies a count, and then that many strings.
* All integers are to be transmitted using network-byte-order.
* All strings are transmitted with a 4-byte int which indicates the length of the string, followed by the string data itself.  
* Strings are not null-terminated.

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
* Some commands are only client-to-server, and some are server-to-client, and a few are both.  Client libraries do not have to implement every command listed here.


| ID (in HEX) | | Description                                             |
|------|--------|-----------------------------------------------------------------|
|      |        | **Handshake**                                                   |
| 0010 | C -> S | [command_hello](#command_hello)                                 |
| 0020 | C -> S | [command_capabilities](#command_capabilities)                   |
| 0030 | S -> C | [command_shutting_down](#command_shutting_down)                 |
| 0040 | C -> S | [command_goodbye](#command_goodbye)                             |
| 0050 | C -> S | [command_ping](#command_ping)                                   |
| 0070 | C -> S | [command_request_serverinfo](#command_request_serverinfo)       |
| 0080 | S -> C | [command_hashmask](#command_hashmask)                           |
|      |        | **Node Operations**                                             |
| 0200 | C -> S | [command_control](#command_control)                             |
|      |        | **Locking**                                                     |
| 1000 | C -> S | [command_lock](#command_lock)                                   |
| 1010 | C -> S | [command_lock_wait](#command_lock_wait)                         |
| 1020 | C -> S | [command_unlock](#command_unlock)                               |
| 1030 | C -> S | [command_lock_touch](#command_lock_touch)                       |
| 1040 | C -> S | [command_lock_expired](#command_lock_expired)                   |
|      |        | **Subscription Events**                                         |
| 1100 | C -> S | [command_subscribe](#command_subscribe)                         |
| 1110 | C -> S | [command_subscribe_full](#command_subscribe_full)               |
| 1120 | C -> S | [command_unsubscribe](#command_unsubscribe)                     |
| 1200 | S -> C | [command_event_added](#command_event_added)                     |
| 1210 | S -> C | command_event_deleted                                           |
| 1220 | S -> C | command_event_modified                                          |
| 1230 | S -> C | command_event_expired                                           |
|      |        | **Data Operations**                                             |
| 2000 | C -> S | [command_get_type](#command_get_type)                           |
| 2010 | C -> S | [command_get_int](#command_get_int)                             |
| 2020 | C -> S | [command_get_string](#command_get_string)                       |
| 2030 | C -> S | [command_get_string_substr](#command_get_string_substr)         |
| 2040 | C -> S | [command_get_string_length](#command_get_string_length)         |
| 2200 | C -> S | [command_set_int](#command_set_int)                             |
| 2210 | C -> S | [command_set_string](#command_set_string)                       |
| 2220 | C -> S | [command_set_substr](#command_set_substr)                       |
| 2300 | C -> S | [command_cas_int](#command_cas_int)                             |
| 2310 | C -> S | [command_cas_string](#command_cas_string)                       |
| 2320 | C -> S | [command_cas_substr](#command_cas_substr)                       |
| 2400 | C -> S | [command_delete](#command_delete)                               |
| 2500 | C -> S | [command_set_keyvalue](#command_set_keyvalue)                   |
| 2520 | C -> S | [command_get_keyvalue](#command_get_keyvalue)                   |
| 2530 | C -> S | [command_delete_keyvalue](#command_delete_keyvalue)             |
| 2600 | C -> S | [command_int_incr](#command_int_incr)                           |
| 2610 | C -> S | [command_int_decr](#command_int_decr)                           |

```
Note: To promote performance on the server, CommandID's less than 0x1000 do not 
      require access to the clustered data.  CommandID's over 0x1000 internally 
      require pipeline locks and need to be done in sequence.  The sub-1000 
      commands do not, and can be handled without going through the more 
      expensive processing pipeline.
```

# RESPONSE CODES

When commands are given, the result code field in the header is zero.  When the operation is 
completed and a reply is given, the command code remains in the header, but the result code will 
specify the result of the action.  The payload for a given result code will always be the same.


| Code | Response                                                                  |
|------|---------------------------------------------------------------------------|
| 0001 | [response_tryelsewhere](#response_tryelsewhere)                           |
| 0002 | [response_unknown](#response_unknown)                                     |
| 0003 | [response_fail](#response_fail)                                           |
| 0004 | [response_notexist](#response_notexist)                                   |
| 0005 | [response_wrongtype](#response_wrongtype)                                 |
| 0006 | [response_toolarge](#response_toolarge)                                   |
| 0010 | [response_ok](#response_ok)                                               |
| 0011 | [response_connect_info](#response_connect_info)                           |
| 0012 | [response_server_info](#response_server_info)                             |
| 0013 | [response_loadlevels](#response_loadlevels)                               |
| 0014 | [response_command_control](#response_command_control)                     |
| 0015 | [response_lock](#response_lock)                                           |
| 0016 | [response_datatype_int](#response_datatype_int)                           |
| 0017 | [response_datatype_string](#response_datatype_string)                     |
| 0018 | [response_data_int](#response_data_int)                                   |
| 0019 | [response_data_string](#response_data_string)                             |
| 001A | [response_data_string_length](#response_data_string_length)               |
| 001B | [response_keyvalue_hash](#response_keyvalue_hash)                         |
| 001C | [response_keyvalue](#response_keyvalue)                                   |


# DATA PRIMITIVES

Different kinds of data can be stored in the cluster.  Several primitives are handled directly.  
In the event that these primitives are not enough, anything can be stored as a binary blob, which 
can be any kind of serialized object.  If you serialize using a portable object notation (such as 
POF, JSON, etc), you can put whatever complex objects that you want in there.

```
Hint:
These data types are also used for parameter passing in network operations.
```
    
| Type    | Bytes      | Storable | Details                                             |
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




# DATA OPERATIONS

Operations on data in the cluster can be done within the cluster, reducing the need for a client to GET a value, modify it, and SET it again.

* Integers Only
  * addition
  * subtraction


# Strings

When strings are mentioned in this document, we are specifically talking about a stream of data of a specified length.  These strings do not necesarily mean C strings (which are a stream of characters terminated by a NULL character).   Strings are defined by a 32-bit signed length, followed by a stream of characters of that length.

This means that the string values stored in a map/key can be a binary blob of data, such as an image file.  It does not have to be a textual string.

    
# Try Elsewhere

Every command could return a reply of [response_tryelsewhere](#response_tryelsewhere).  This is indicating that the server is going offline and the client needs to connect to a different server.  This reply is not going to be listed below for every message, but it can be received at any time.  The client needs to gracefully recover whenever this occurs.



# MESSAGE STRUCTURES.

## Commands

***
### command_hello
This command is used by clients when they connect to a node.   It contains a string which is used for authentication.  If the authentication information is not compatible with the cluster server's security settings, the connection will be dropped. 

```
Code: 0x0010
```

Payload:
* string - [client authentication block](Client-Authentication)

Replies:
* [response_ok](#response_ok); on success.
* [response_fail](#response_fail); if the authentication was incompatible.

***
### command_capabilities

This command is used by clients and servers to ensure that the other end knows certain 
commands.  By providing the commandID, the server will respond with an 'ack', or an 'unknown' 
depending on if it knows it or not.   This can be used to avoid using certain commands 
the server doesn't know how to handle.

No state of this operation will be made by the server.  It does not unlock 
capabilities, nor put the server in any sort of compatibility mode.   It is 
merely a way for a client to determine if a server supports a particular command 
prior to actually attempting to perform that particular plan.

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
This command is used by **server** to tell client nodes that it is shutting down. 
* It does not contain any additional information, so it remains merely a header.
* This command is specifically sent from server client.
* When a client receives this command from a server node, it can mark that server as shutting down and will not attempt to connect to it for a short period of time.
* Similar to the [command_goodbye](#command_goodby) except that it also implies not to try connecting back to the serv
```
Code: 0x0030
```
Payload:
* none

Replies:
* [response_ok](#response_ok); there is no failure condition that will mean anything.

***
### command_goodbye
This command is used by **clients** to indicate to the server that the connection is about to be dropped. 
* It does not contain any additional information, so it remains merely a header.
* This command is sent from client to server.
* It is also valid to simply close the connection.
* This command may seem similar to the [command_shutting_down](#command_shutting_down) command, but they perform completely different operations.   
* When a [response_ok](#response_ok) is received, the connection can be closed.
* The client connection that **sent** the command_goodbye is expected to be the one that actually closes the socket.  But if it takes too long to get a reply, the client will likely close it anyway, but it will be cleaner if the caller closes the socket as soon as it receives the response_goodbye_ack.
* it will cause all registered events for this client to be cleared, buffers to be reduced, and so on.
* If the client sends a goodbye and then changes its mind, its capabilities will be diminished, and the server may drop the connection anyway.
```
Code: 0x0040
```
Payload:
* none

Replies:
* [response_ok](#response_ok); there is no failure condition that will mean anything.

***
### command_ping
This command is used by the **client** to ensure that the server node is responding.  The client can send it periodically if it wants, although it is not required.  The client does not need to implement responding to these commands as the server will not send them.
```
Code: 0x0050
```
Payload:
* none

Replies:
* [response_ok](#response_ok); there is no failure condition that will mean anything.

***
### command_request_serverinfo
This request asks the server to send server information for a particular hashmask.  It will return a [response_server_info](#response_server_info) with the information for the the primary and secondary servers that handle that hashmask. This is typically used by servers to get a full list of servers in the cluster, and clients when they first connect to a node so that they have a list of the other servers in the cluster in case they lose connection and must connect to another node.
```
Code: 0x0070
```
Payload:
* long; hash to look up

Replies:
* [response_server_info](#response_server_info); there should not be a fail condition, otherwise the cluster would be broken.


***
### command_hashmask
Sent from a server node to all connected nodes, indicating an updated hashmask.   Server nodes, and Clients that connect to each server node would need to keep track of the hashmasks to know which server to talk to.   Clients that do not connect to each server will not care and can discard these messages.   Clients will receive this message as the cluster adjusts to the environment, but the client does not need to handle this information if it doesn't want.   This is really only useful if the client intends to be connected to each server node for maximum performance.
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
### command_control
A client (if it has appropriate authentication) can tell the cluster to do certain operations.  These operations are fairly complex, so rather than creating a new command for each kind of operation, they will be encapsulated by this single one.   The command-block is a JSON structure will all the information required.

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
### command_lock

Set a cluster-wide lock.  Does not actually restrict access, but it is a mechanism where developers can co-ordinate the activities of multiple clients in regards to the cluster.
* If successful, this command will return a lock code.  This code must be used to unlock the lock.  This is so that other processes dont unlock something that it didnt lock.
* If the lock already exists, this will return a response_fail.  The client is then encouraged to try again.
* The client does not have to remain connected to the cluster for the lock to remain.
* If the server is unable to accept the lock, it will return immediately with response_fail.  If you want the server to wait until the lock becomes available, then you should use [command_lock_wait](#command_lock_wait).
* 
```
Code: 0x1000
```
Payload:
* long; hash of the actual name of the lock.
* long; timeout failsafe (in seconds).

Returns:
* [response_lock](#response_lock); if the lock was not already set by another request.  This returns a lockcode that must be used to unlock the lock.
* [response_fail](#response_fail); if the lock was previously set, then another cannot request the same one.



***
### command_lock_wait
Similar to [command_lock](#command_lock) except it will wait the specified timeout before returning a fail if it is unable to obtain a lock.
```
Code: 0x1010
```
Payload:
* long; lock_hash
* long; failsafe timeout (in seconds).
* long; locking timeout - time in mili-seconds to wait before giving up on the lock.

Returns:
* [response_lock](#response_lock); on success.  This returns a lockcode that must be used to unlock the lock.
* [response_fail](#response_fail); if timeout is exceeded.


***
### command_unlock
Unlock a specified lock.
```
Code: 0x1020
```
Payload:
* long; lock_hash
* long; lockcode

Returns:
* [response_ok](#response_ok); if the lock was successfully released.
* [response_fail](#response_fail); if the lockcode was invalid.

***
### command_lock_touch
Since locks are given a failsafe timeout, this command is able to reset the timeout on a lock.  This will allow a client to set a lock with a very low failsafe timeout, yet perform lengthy operations by periodically reseting the timeout.
```
Code: 0x1030
```
Payload:
* long; lock hash
* long; lock code
* long; new failsafe timeout

Replies:
* [response_ok](#response_ok); if the lock is still valid, and timeout has been renewed.
* [response_fail](#response_fail); if the lock has expired, or the lock code is invalid.


***
### command_lock_expired
If the lock has expired, it will attempt to send a command to the connected client that owns the lock.  This may not always be possible.
```
Code: 0x1040
```
Payload:
* long; lock hash

Replies: 
* [response_ok](#response_ok); 

***
### command_subscribe
Subscribe to be notified of activity on a keyhash.   The subscription is only valid while the client maintains a connection to the server.   If the client is using direct connections to each node, when the items move to different server nodes (client receives updated hashmasks), then the client could subscribe for the item on the other server node.   Events will still be relayed however.

If the map doesn't exist (or all items in it have expired), the subscription still succeeds and the client will be notified when a new item is added.

When activity happens on the specified map, it will send one of the following commands to the client.
* [command_event_deleted](#command_event_deleted)
* [command_event_modified](#command_event_modified)
* [command_event_expired](#command_event_expired)

```
Code: 0x1100
```
Payload:
* long; maphash

Replies:
* [response_ok](#response_ok);


***
### command_subscribe_full
Subscribe to be notified of activity on a maphash. This command is just like [command_subscribe](#command_subscribe) except it will generate events for the data already in the specified map.

```
Code: 0x1110
```
Payload:
* long; maphash

Replies:
* [response_ok](#response_ok);


***
### command_unsubscribe
Remove the subscription.
```
Code: 0x1120
```
Payload:
* long; maphash
* long; keyhash

Replies:
* [response_ok](#response_ok);

***
### command_event_added
When a new item of the specified map is added to the cluster, this message is sent to the client that subscribed to it. 
NOTE: That this command will be sent when an item of any type is added.
```
Code: 0x1200
```

Payload:
* long; maphash
* long; keyhash

Replies:
* [response_ok](#response_ok);

***
### command_event_deleted
When a singular item is deleted, this command is sent to the client that initiated the subscription.

```
Code: 0x1210
```

Payload:
* long; maphash
* long; keyhash

Replies:
* [response_ok](#response_ok);


***
### command_event_modified
When a singular item is is modified, this command is sent to the client that initiated the subscription.

```
Code: 0x1220
```

Payload:
* long; maphash
* long; keyhash

Replies:
* [response_ok](#response_ok);


***
### command_event_expired
When an item expires, this command is sent to the client that subscribed to it

```
Code: 0x1230
```

Payload:
* long; maphash
* long; keyhash

Replies:
* [response_ok](#response_ok);


***
### command_get_type
Return the type of data that is in the value.  
See [response_data_type](#response_data_type) for return values.

```
Code: 0x2000
```
Payload:
* long; map hash
* long; key hash

Returns:
* [response_datatype_int](#response_datatype_int); If data item exists and is an int.
* [response_datatype_string](#response_datatype_string); If data item exists and is a string.
* [response_notexist](#response_notexist); if data item does not exist.


***
### command_get_int
Get an integer (64-bit) key/value pair.
```
Code: 0x2010
```
Payload:
* long; map hash
* long; key hash

Replies:
* [response_data_int](#response_data_int); return the integer data.
* [response_wrongtype](#response_wrongtype); if that data exists, but not an integer.
* [response_notexist](#response_notexist); if that data does not exist.


***
### command_get_string
Get a string key/value pair.  Note, that this operation will return the entire string as one reply, even if the stored string is very large.  Getting a 2gb string from the cluster could result in significant performance problems for both server and client.  If you know the string is likely to be larger than... say 64kb, then it might be better to get it in parts using [command_get_string_substr](#command_get_string_substr).

The max_length field is used to avoid retrieving strings that are too large.   For example, if a very large string is set, it can cause performance problems returning such a large string.   To obtain the string in parts, you need to use [command_get_string_substr](#command_get_string_substr).

NOTE: You cannot use the max length field to only retreive part of the string.  If the string is larger, then it will return [response_getstr_toolarge](#response_getstr_toolarge).
```
Code: 0x2020
```
Payload:
* long; map hash
* long; key hash
* integer; max length (0 means no limit)

Replies:
* [response_data_string](#response_data_string); return the string data.
* [response_toolarge](#response_toolarge); the string is too large.
* [response_wrongtype](#response_wrongtype); if that data does exist but is not a string.
* [response_notexist](#response_notexist); data does not exist.

***
### command_get_string_substr
Gets a portion of a string.
The Start position indicates the start of the string to return. 
If the Length is given as 0, then it will return till the end of the string.   If the Length is non-zero, then it will return up to that length.  If the string is not long enough to return up to that length, it will fail.

For example, if the value has a length of 20, and it is asked a Start of 5, and a length of 50, it will reply with a fail because the string was not long enough.
If you are not sure how long the string is, you can get that information from [command_get_string_length](#command_get_string_length).  Alternatively, use 0 as a length, to return everything till the end.

If a stored string is very large, this command can be used to get it in peices.  It may be beneficial to use a [Cluster Lock](Cluster-Locks) to ensure that the item isnt changed while it is being obtained, or the Value Hash can be used to determine that the value has changed, and to abort and retry the get.  The method chosen should be determined based on your expected data patterns.

This command will return a [response_data_string](#response_data_string) which will include a value hash.  This value hash is not the hash of the sub-string, but the valuehash of the entire string.  This can be used to determine that the contents of the string has changed between operations.

```
Code: 0x2030
```
Payload:
* long; map hash
* long; key hash
* integer; start position (0 being the first character)
* integer; length (0 indicates; to the end of the string)

Replies:
* [response_data_string](#response_data_string); if the string exists, and within the specified bounds.
* [response_wrongtype](#response_wrongtype); if the string exists, but is the wrong type
* [response_notexist](#response_notexist); if the string does not exist.

***
### command_get_string_length
Return the length of the string, 
```
Code: 0x2040
```
Payload: 
* long; map hash
* long; key hash

Returns:
* [response_data_string_length](#response_data_string_length); if value is found, and of the correct type.
* [response_wrongtype](#response_wrongtype); if value is found but is not the correct type.
* [response_notexist](#response_notexist); if value is not found.


***
### command_set_int

Set an integer.  If this is used to overwrite a value, it will also override the type.  In other words, if if the existing value is a string, after this operation, the stored value will be an integer.  It does not convert between types.

```
Code: 0x2200
```

Payload:
* long; map hash
* long; key hash
* integer; expires (in seconds from now, 0 means it never expires, -1 means keep existing expiry)
* long; value (to be stored).

Replies:
* [response_ok](#response_ok); there is no reason why this would fail.

***
### command_set_string

Set a variable length string.  If this is used to overwrite a value, it will also override the type.  In other words, if if the existing value is an integer, after this operation, the stored value will be a string.  It does not convert between types.

```
Code: 0x2210
```

Payload:
* long; map hash
* long; key hash
* integer; expires (in seconds from now, 0 means it never expires, -1 means keep existing expiry)
* string; value (to be stored).

Replies:
* [response_ok](#response_ok); there is no reason why this would fail.

***
### command_set_substr
Set a partial section of a string.  Care needs to be taken when using this operation.   [command_cas_set_substr](#command_cas_set_substr) might be a better option.

If the starting position is 0, and the value doesn't already exist, then this operation is essentially the same as [command_set_string](#command_set_string).
Otherwise, this command will fail if the value doesn't already exist, or if the existing value is the wrong data type (an integer).

If the string exists, but is not already long enough to replace, this command will make the string longer.   

```
Code: 0x2220
```

Payload:
* long; map hash
* long; key hash
* integer; expires (in seconds from now, 0 means it never expires, -1 means keep existing expiry)
* integer; starting position
* string; value portion to be stored.

Replies:
* [response_ok](#response_ok); if the new string portion was stored successfully.
* [response_wrongtype](#response_wrongtype); if the existing value is not a string.
* [response_notexist](#response_notexist); if the string doesn't exist and starting position was not 0.

***
### command_cas_int

See [Check and Set](Check-and-Set).

Set an integer if the value in the cluster has not changed.  The original value does not have to be an integer, it is simply matching the ValueHash that is supplied.

```
Code: 0x2300
```

Payload:
* long; map hash
* long; key hash
* long; previous value hash.
* integer; expires (in seconds from now, 0 means it never expires, -1 means keep existing expiry)
* long; value (to be stored).

Replies:
* [response_ok](#response_ok); if the valuehash matched.
* [response_fail](#response_fail); if the value in the cluster has changed, and the ValueHash no longer matches.


***
### command_cas_string

See [Check and Set](Check-and-Set).

Set a variable length string if the value in the cluster has not changed.

```
Code: 0x2310
```

Payload:
* long; map hash
* long; key hash
* long; existing value hash
* integer; expires (in seconds from now, 0 means it never expires, -1 means keep existing expiry)
* string; value (to be stored).

Replies:
* [response_ok](#response_ok); 
* [response_fail](#response_fail); if the stored item was not the same, 

***
### command_set_substr

See [Check and Set](Check-and-Set).

Set a partial section of a string, if the string has not changed.    NOTE: That this operation cannot be used multiple times using the same ValueHash.  The ValueHash will have changed after this operation has been performed.

Some Constraints:
* If the starting position is 0, and the value doesn't already exist, then this operation will fail.
* If the existing entry is not a string, then this operation would fail.
* If the string exists, but is not already long enough to replace, this command will make the string longer.   

```
Code: 0x2320
```

Payload:
* long; map hash
* long; key hash
* long; existing value hash
* integer; expires (in seconds from now, 0 means it never expires, -1 means keep existing expiry)
* integer; starting position
* string; value portion to be stored.

Replies:
* [response_ok](#response_ok); if the new string portion was stored successfully.
* [response_fail](#response_fail); if the stored value has changed.
* [response_wrongtype](#response_wrongtype); if the existing value is not a string.
* [response_notexist](#response_notexist); if the string doesn't exist and starting position was not 0.


***
### command_delete

Remove a value from the cluster.  Note that there is no such thing as an empty map.  If the last item from a map is removed, essentially the whole map is removed.  Also, this process will not automatically remove any keyvalues that have been stored using [command_set_keyvalue](#command_set_keyvalue).   

The command will not return until the item has been removed from the active cluster (this means that the item may momentarily exist on the backup nodes).

The server does not support non-waiting deletes, but the client implementation does not have to wait for a succesful reply before moving on to other things.

NOTE: Items that have been expected to have expired, do not also need to be specifically deleted.  Expired items are gone when they expire.   Internally though, the expired items may not be removed from the server straight away, but will eventually be cleaned up... so depending on your usage patterns, it may be beneficial to delete items even if you expect them to have expired, as it will force those items to be cleaned up.   This only applies under certain circumstances where the server is under pressure because of the way you use it.

```
Code: 0x2400
```

Payload:
* long; map hash
* long; key hash

Returns:
* [response_ok](#response_ok); if successful
* [response_notexist](#response_notexist); if the item was not able to be found, also returned if the item had expired.

***
### command_set_keyvalue

Set a keyvalue hash.   When items are stored in the cluster, they are referenced only by hashes.  For example, you may have a key of "CustomerID".  This gets converted into a hash which is a 64-bit number.   The server then does not actually know that the data is called "CustomerID".   If the client requires the actual "CustomerID" text to be stored in the cluster (as apposed to in code or config), then the client can set the keyvalue.

An expiry can be set so that entries can be removed automatically after some time.  This may not be useful to everyone but allows for data to be cleaned up over time.

To avoid abusing this data set, the client node cannot specify the hash that they want the keyvalue to be stored against.  The server will calculate the the hash based on the data given.  The client will then be given the calculated hash.  The client can use this to verify that its hash calculation matches the servers.

Note: The keyvalue doesnt have to be just a hash of a key.  It can be a hash of anything.  It can be a hash of the Map name, the Key Name, the Lock name... even a hash of a value.   This data can be used as a simple and restricted one-dimensional array (using the hash as a key).   The contents of this array is distributed over the cluster so that the KeyValue details are actually stored in the same server as the Key is.  They are by nature kept together.

```
Code: 0x2500
```

Payload:
* integer; expiry (in seconds, 0 indicates to never expire).
* string; keyvalue

Returns:
* [response_keyvalue_hash](#response_keyvalue_hash); the calculated hash of the string provided.

***
### command_get_keyvalue

Get the keyvalue based on the provided hash.  Keyvalues are always strings.
```
Code: 0x2520
```
Payload:
* long; hash

Returns:
* [response_keyvalue](#response_keyvalue); if stored as string
* [response_fail](#response_fail); if the keyvalue was not found.


***
### command_delete_keyvalue
Delete a keyvalue from the cluster.  This does not delete any data in maps, it merely removes the keyvalue that was specifically stored to identify that hash.  The items in the maps, can still be accessed via their calculated hashes.
```
Code: 0x2530
```
Payload:
* long; hash

Returns:
* [response_ok](#response_ok); if the keyvalue was in the system and has been deleted.
* [response_fail](#response_fail); if the keyvalue was not in the system.

***
### command_int_incr

Increment an existing integer item (or essentially do a SET if the item does not exist).  This can be used in many cases instead of requiring a Lock.

The 'amount' specified is a signed long.  This means that if you provide a negative number, you can actually do a decrement with this command.

Rollovers will not be allowed and will return a fail. 

```
Code: 0x2600
```

Payload:
* long; map hash
* long; key hash
* long; amount

Replies:
* [response_data_int](#response_data_int); if increment was successful.
* [response_fail](#response_fail); if a rollover would occur, in which no data was modified.

***
### command_int_decr

Decrement an existing integer item (or essentially do a SET if the item does not exist).  This can be used in many cases instead of requiring a Lock.

The 'amount' specified is a signed long.  This means that if you provide a negative number, you can actually do an increment with this command.

Rollovers will not be allowed and will return a fail.

```
Code: 0x2610
```

Payload:
* long; map hash
* long; key hash
* long; amount

Replied:
* [response_data_int](#response_data_int); if decrement was successful.
* [response_fail](#response_fail); if a rollover would occur, in which no data was modified.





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
### response_notexist
If the key was not found.
```
Code: 0x0004
```
Payload:
* none


*** 
### response_wrongtype
If the key was found, but was not the type that was requested.
```
Code: 0x0005
```
Payload:
* none

***
### response_toolarge
Returned when the stored string is larger than the limit specified.  It returns the actual length of the string.
```
Code: 0x0006
```
Payload:
* long; value hash - used to determine if the value was changed in between operations.
* integer: string length




***
### response_ok
General acknowlege response.
```
Code: 0x0010
```
Payload:
* none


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
### response_command_control
JSON reply from the command control request.
```
Code: 0x0014
```

Payload: 
* string - reply (JSON Structure specific to the command)



***
### response_lock
When a lock is requested, if successful, it returns a lock code.  This lock code is required to unlock that lock.
```
Code: 0x0015
```
Payload:
* long; lockcode - the code that will be required to unlock the lock.



***
### response_datatype_int
The datatype of the specified item is an integer (64-bit)
```
Code: 0x0016
```
Payload:
* long; valuehash

***
### response_datatype_string
The datatype of the specified item is a string.
```
Code: 0x0017
```
Payload:
* long; valuehash


***
### response_data_int
The integer (64-bit) result from a key lookup
```
Code: 0x0019
```
Payload:
* long; map hash
* long; key hash
* long: value hash
* long; value


***
### response_data_string
The String (32-bit length) result from a key lookup
```
Code: 0x001A
```
Payload:
* long; map hash
* long; key hash
* long: value hash
* string; value

***
### response_data_string_length
The length of a requested string.
```
Code: 0x001B
```
Payload:
* long; length

***
### response_keyvalue_hash
When a keyvalue is stored, the calculated hash is returned.
```
Code: 0x001F
```

Payload:
* long; keyvaluehash

***
### response_keyvalue
Returns the stored string associated with a particular keyvalue hash.
```
Code: 0x0020
```
Payload:
* string; keyvalue

