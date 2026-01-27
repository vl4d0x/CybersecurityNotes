The correct name is TLS, SSL is the predecesor, but ppl still call this protocol SSL.

SSL is a protocol to stablish a connection between two hosts (like a server and a computer).

This protocol is in charge of the management of the _certificate_, which is the very first step before sharing their public keys to connect.

So it works for _authenticate communications_.
And _encrypt data_.

## Step to step

### 0. Preconditions
TCP connection stablished (Three way handshake).
Client knows _hostname_ and that's it (it will need the correct certificate from the server later).

### TLS handshake
Is the process that starts the communication session that uses TLS.

Procedures in TLS handshake:
- Specify which version of TLS they will use 
- Decide in which cipher suites they will use (below more information)
- Authenticate the identity of the server via the public key and the SSL certificate authority's digital signature.
- Generate symmetric keys in order to use symmetric encryption after the handshake is complete.


Depending on the cipher suite, the process may be different.
The RSA is considered insecure because if someone gets the private key, he can decrypt your messages.
You can record messages and later get the key, so you can decrypt it, haha.

RSA is used before TLS1.3
In TLS1.3 almost everything is encrypted after server hello.

#### 1. The 'client hello' message:
The client sends a hello message containing:
- Which TLS versions it supports
- Cipher suites supported
- String of random bytes called "client random"


