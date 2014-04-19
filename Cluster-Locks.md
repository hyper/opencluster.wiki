OpenCluster provides a distributed method for creating locks.


***
**Note:** There is alternative method of storing data without the need of locks, called [Check and Set](Check-and-Set).
***

Locks are an important synchronisation method to ensure that data isn't being modified when it can interfere with another operation.

Lock are initiated with a binary string identifier, and receives a lock token which uniquely identifies that instance of the lock.  The lock token is used for all interactions with that lock.   It does not physically lock any data stored in the cluster, but it allows the developer to group actions.   These locks work similar to a Mutex in a threading model.

The locks are distributed within the cluster based on the resolved hash of the name, in the same way that key-hashes are.  In other words, the key indicates which server is responsible for the lock.

When a lock is requested, a unique code is returned, or otherwise called a token.  In order to unlock the lock, that token must be supplied.

The token, also allows a client to connect to other servers in the cluster, and control the same lock.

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

* When setting a lock, the client calls the LOCK command, and provides, the hash of the lock, the lockTimeout, and the idleTimeout.
* The lockTimeout is the amount of seconds to wait if a lock of the same hash already exists.  If it is unable to obtain the lock within that time, it will return a failure indicating lock timeout.
* When a lock is obtained, a unique token representing that lock is returned.
* Once the lock is estabilished, the client that made the request will need to remain connected to the server.  If it loses connection to the server, it has until that idleTimeout to connect to another server and provide that unique token.  


	
	


	
	

	
