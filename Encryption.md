Encryption can be used on server-to-server communications as well as client-to-server communications.

It will use a random symetric key that is negotiated at connection time.  Each connection would have a different key.

The server will have a private key, and the client will need a corresponding public key (included in the conninfo) to be able to connect.

This means that in order to be able to communicate to the cluster, a client must first have a valid conninfo file that includes the public key.   Once the client is connected to one server, it can get the conninfo details from the other servers in the cluster.

### Enforcing.

The cluster can be used by clients that communicate with encryption, or without encryption.  By default the client chooses whether it wants to encrypt the data or not.

There may be situations where the implementation requires that all client communications are encrypted.  In this case, a param is included in the conninfo file that indicates that encryption is required.  If a client tries to connect and do anything other than a COMMAND_ENCRYPT, then the connection would be dropped.

If a cluster starts out as non-enforced, and you want it to start enforcing it, then you will need to adjust the conninfo files of each server, and drop them out of the cluster and restart them.

A tool could potentially verify this by connecting to the cluster, and then asking for the conninfo details for each server (by finding the mask and asking serverinfo details for each bucket in the cluster).

### Client Negotiation.

The same negotiation process works for Client-to-Server and Server-to-Server encryption.

1. Client, if it doesn't already will need its own private key.  This implementation specific, but it can be generated on the fly.
1. Client connects, and performs the command COMMAND_ENCRYPT, providing its own public key.
1. Server receives the COMMAND_ENCRYPT and extracts the clients public key.
1. Server generates a random session key.
1. Server encrypts the session-key with the clients public key.
1. Server returns the encrypted session-key as a String param to the client (as a reply to the COMMAND_ENCRYPT).
1. Client receives the reply and decrypts the session-key using their private key.  That session-key is required for all communications for now on between the server and this client.  This means that each client connection uses a different session-key, and at no point is it sent un-encrypted over the wire.
1. Communications now first go through the encryption layer.

### Secured Communications protocol.

Data is sent essentially the same as the String values (but not quite exactly the same).

Due to the nature of the encryption, data needs to be encrypted in blocks the same size as the key.   If the symetric session key is 8 bytes, then that means that each encrypted block needs to be in multiples of 8 bytes.   To accomplish this, we need to do padding.  A very simple way, is to simply pad the remaining bytes up until the 8 byte boundary with random chars, and then encrypt it all... but when we send the length of the string, we dont mean the length of the encrypted blocks, we mean the length of the actual string up to the padding.

* So if we want to send 11 bytes of data.  We need to round up the buffer to the next 8 bytes... which is 16.  
* So we have a buffer that is 16 bytes.
* We copy the 11 bytes to the buffer.
* We put random chars in the next 5 bytes.
* we encrypt the 16 byte buffer.
* We send the length, which is the value 11.
* We send the encrypted data, which is 16 bytes.
* The receiving side will receive the length as 11.
* It will get the data from the socket, rounded up to the next 8 byte boundary (16 bytes).
* It will decrypt the 16 bytes.
* It will take only 11 bytes from that decrypted buffer, and ignore the remaining.

Note that the server may want to limit the size of the data packets it sends, although it will need to accept packets of any size that fits. It is possible that the server may want to store the encrypted parts taht are over a certain size into memory backed files, which would allow it to handle large chunks of data a peice at a time.... although it may be just as efficient to just allow the kernel to swap stuff out.   Since we know at the start how big the next chunk is, we can pre-allocate space.

It would be very difficult to process the data in peices, without also delving into the deeper protocol.

