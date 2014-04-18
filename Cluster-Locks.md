OpenCluster provides a distributed method for creating locks.

Note: There is alternative method of storing data without the need of locks, called [Check and Set](Check-and-Set).


Locks are an important synchronisation method to ensure that data isn't 
being modified when it can interfere with another operation.

Lock are initiated with a binary string identifier, and receives a lock token which uniquely identifies that instance of the lock.  The lock token is used for all interactions with that lock.   It does not physically lock any data stored in the cluster, but it allows the developer to 
group actions.   These locks work similar to a Mutex in a threading 
model.

The locks are distributed within the cluster based on the resolved hash of the name, in 
the same way that key-hashes are.  In other words, the key indicates 
which server is responsible for the lock.

When a lock is requested, a unique code is returned.  In order to 
unlock the lock, that unique code must be supplied.

In traditional systems, when a client requests a lock from a 
server, the client would need to maintain a connection to that server.  
If the client loses the connection, the lock is released.  In 
OpenCluster we cant maintain that restriction because buckets can be 
moved around from server to server to keep the cluster balanced when server nodes are removed from the cluster.  
Therefore, the server responsible for the lock may change.  So a client 
may be in a position where the server it got the lock from may 
dissapear, but the lock remains in the cluster, but on a different 
server.

When a cluster lock is created, it specifies a Timeout value (in 
seconds).  This timeout value means that if the client is lost from the 
cluster for that amount of time, the lock is released.  Developers 
should choose this value carefully.  Too high a timeout and the system 
could get blocked for too long if a client dies.  If the timeout is too 
low, then locks could get dropped too quickly if a client is moving 
connections from server to server. Normally 15 seconds would be 
appropriate.  Every situation is different though.


## Client Implementation.

### Setting a Lock

The client has two options to set a lock.  CLUSTERLOCK_LOCK, and CLUSTERLOCK_LOCK_WAIT

If the client chooses to do a CLUSTERLOCK_LOCK operation, it will attempt to create the lock which provides a binary string as a name.   If the lock already exists, then it will return a fail.  The client can continue to attempt the lock, or it can register for when the lock is released.

If the client chooses to do a CLUSTERLOCK_LOCK_WAIT, the server will not return a reply until either the lock is granted, or the timeout is reached.




	
	


	
	

	
