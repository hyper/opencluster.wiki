Check and Set is a method where a new value is only stored if it has not already been updated by some other operation.

Alternatively this means that it will update the value if it has not been changed by something else.  If something else changed it, then your value is now invalid.

1. Client gets a value from the cluster, which includes a hash on the value, we will call this a token.  
3. User application performs some operation on that value.
4. Client called CheckAndSet method, including the token and the new value.
5. Server compares the token against what it thinks the token should be (based on the hash of the value).
6. If token had not changed, Server stores new value, generating a new token for the new value.
7. If token had changed, server does not store new value, and returns an error.

### When to use Check and Set

Check and Set, where it is feasible, is often better than using Locking if you expect conflicts to be rare.