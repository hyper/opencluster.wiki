Distributed Processing

When the cluster node starts up it will look in a specific directory for some scripts that will be used to execute operations.
These scripts will be called 'wrapper' scripts.  They are purely to access a runtime service and run some base code.

For distributed processing to be available, those wrapper scripts will need to be setup and running, on ALL of the cluster nodes (since it is assumed that each cluster node will have at lease 1 primary bucket)

The wrapper script may also need to loop, because the base script might have to exit after processing, to clear its buffers.  Not sure about that though.

Those scripts, would be like....
java.sh
it would run a java instance, with some base code that connects to the server, and waits for operations.

so, if you want to execute some code.
you would specify
* the 'handler'
* the map/hash containing the code
* An array of the maphash's that need to be pushed to the remote process.

The code script does an inline compile (you can do that in java, right?)
which hooks into the base code already running
the server node will then push all the data that fit that map/hash filter construct (whatever that ends up being)
to the handler process
the hook code in that process does whatever processing it needs to do, and returns data.
all the data from all the nodes, will be returned to the client that requested it.
plausable?
I figure the map/key filter, can be a JSON construct which gives some flexibility.... 
you provide an array of the maphashes that you are interested in, 
and inside each of those maphash elements in the array, you can optionally provide a list of keyhashes.. or an array of regex filters to be checked against the keys.
I'm not actually very keen on that level actually
so if you dont need that, I'd rather not keep it




Locking.

We may want to implement some cluster-wide locking of those maps, when running remote processes.