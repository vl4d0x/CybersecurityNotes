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

#### Key exchange
We have several algorithms we can use to exchange keys

One of them is: **RSA**. 

#### TLS certificate

##### RSA (TLS <1.3)
Using RSA the algorithm follows the next instructions:

The original website provide the CA a digital signature, which contains a public key, to encrypt a message. The client encrypts the message and sends a "challenge". 

If the website is able to send back the decrypted message, then it is the true server
_Vulnerability ->_ A hacker can sniff in the network for 5 years, and then hack the server and own the private key, this way, he can decrypt the 5 years messages ;0.
That's why RSA is not longer used in modern servers (but maybe it is, I've seen it in ssh multiple times).

##### Diffie-Hellman + Signatures (TLS > 1.3)
Diffie-Hellman is a mathematical problem that is the foundation for many cryptographic protocols (such as tls).

There are some mathematical operations for secret key exchange, it seems like magic, let's learn it if we need so.


