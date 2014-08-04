The connection string is a JSON structure that is flexible to provide a number of connection options.   

It is given to the server when it starts, and that server passes that information on to the rest of the cluster.

An example Connect Info string might be something like:


```
{
  "name":"node-1",
  "ip":"10.1.2.40",
  "port":"3388"
}
```

Which can be even more complicated.

```
{
  "ranges" : [
    { 
      "range":"10.1.1.0/24",
      "connect": {
        "ip":"10.1.1.45",
        "port":3388
      }
    },
    {
      "range":"*",
      "connect": {
        "ip":"clusterhost",
        "port":3388
      }
    }
  ]
}
```

Notes:
* This connect info is specific for this particular node.
* that info is what it gives to all the other nodes
* and it will be passed to the clients that ask for a list of servers in the cluster to connect to
* that is why it needs to be slightly flexible
* also... it could have an IP:port to connect to for clients, and could have a seperate connection data for * server nodes that want to talk to that server node.
* so you can give ranges....
* like, from range XX to range YY, connect to AA:BB,  from range YY to ZZ, connect to CC:DD
* or
* IP connectiong info
* plus UDP connection info
* or IP6 connection info
* all in a static JSON block of text.
* then... that block can be hashed, and that hash used to identify server nodes.
