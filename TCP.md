TCP is a _connection-oriented_ protocol that establishes a virtual connection before transmitting data by using the _Three way handshake_. This connection is maintained until the data transfer is complete, and the devices can send and receive data as long as connection is alive.

A _port_ is a 16-bit number which represents the place where the data is _ready to be sent_.
The _ephemeral port_ is another _random_ number used by a client to request data.

So, imagine we do a request for a web page to a server.
Us, the client, use a random ephimeral port (which is connected to the desired application, such as firefox), and the server will use the port 80 (for http) this is not a random number, but this is a _fixed_ number.

So the well-known ports are currently listening for connections.

Good chatgpt summary:
- 🔧 **Non-ephemeral ports = services offered (e.g. server port 80 for HTTP)**
    
- 🔄 **Ephemeral ports = temporary channels for the client to receive server responses**

TCP offers a byte-stream to applications.

In the TCP header, some of the important info it has to have is the source and destination port, the checksum, data (and other stuff).


