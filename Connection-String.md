The connection string is a JSON structure that is flexible to provide a number of connection options.   

It is given to the server when it starts, and that server passes that information on to the rest of the cluster.

An example Connect Info string might be something like:


```
{
  "IP":"10.1.2.40",
  "Port":"3388"
}
```

Which can be even more complicated.

```
{
  "Ranges" : [
    { 
      "Range":"10.1.1.0/24",
      "Connect": {
        "IP":"10.1.1.45",
        "Port":3388
      }
    },
    {
      "Range":"*",
      "Connect": {
        "IP":"clusterhost",
        "Port":3388
      }
    }
  ]
}
```