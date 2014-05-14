
Client authentication Block is a subset of the [Server Authentication Block](Server-Authentication).

It is passed by the client to the server when it performs the HELLO sequence.   It is a JSON structure that needs to be compatible with the structure setup on the server.  If it is not compatible, the HELLO operation will fail.