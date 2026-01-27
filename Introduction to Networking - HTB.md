A network enables computers to communicate.

There is a wide array of _topologies_, _mediums_, and _protocols_ (such as TCP, UDP, IPX) that can be used to facilitate the network.
It is important to understand of networks, because if a network fails, the error may be silent, causing us to miss something.

In a environment, it is important to be stealth, we can scan ports and connect to the internet via a printer connected to the network, but it would be very weird and obvious that someone is attacking the network.

![[Pasted image 20250716170140.png]]

The networks are all subdivided into more subnetworks, such as the Home Network or the Company Network.


#### OSI model

![[Pasted image 20250729194916.png | 800]]
When we send some stuff on the internet (or in a network), we have a _PDU (Protocol Data Unit)_ for each layer, it could be a packet for IP or a frame for TCP.
In each layer, the OSI model adds some info, a header.
Viewing this shit from the receiver perspective, we receive a whole package (encapsulated) in the form of bits, the NIC translates and prepares data for the upper layer, every layer does the same, until we get the original data, a simple jpg via https, for example, or a website.


![[Pasted image 20250729200212.png]]

##### 7 -> Application layer
Among other things, this layer controls the input and output of data, and provides the application functions.
It defines the _protocols_ and services used by _application software_ to communicate over the network. It is the interface for the software developers building a website, for example.

Some protocols the application layer concern are: HTTPS, DNS, FTP, SMTP, _enabling user-level processes to send data_.

An example of layer 7 could be the message: `GET /index.html HTTP/1.1`

There are A LOT of vulnerabilities here, working and intercepting HTTP request, we _need_ to be a master in this layer.
##### 6 -> Presentation layer
Here we compress/decompress, encrypt/decrypt data.
In HTTPS for example, TLS encryption is performed.
Here the serialization, such as a JSON is performed.

Some common vulnerabilities are found in deprecated encription, or _serialization_ vulnerabilites, where we can send serializable objects with convinient values.
##### 5 -> Session layer
It manages the connection between the two computers it is responsible for starting, maintaining and terminating the communication.

It handles _authentication_, _session restoration_, and _session token synchronization_.

Basically, it handles _when_ they are going to talk, if there is some interruption, where they leaved the conversation, and keep track of the _authentication token_.

The session layer is not just a step in the OSI model, but it is active the whole session!
Its job is to maintain the communication.

In pentesting, we can Hijack, poision, or bypass the context of session.

_Session tokens_ (Cookies, JWT, OAuth cookies) is an essential concept in web applications

Some vulnerabilities include: Hijack a session (steal a token and become the user), Session fixation (Control the token the victim will use), Poor session time out (tokens never expire or are reusable).

The difference between layer 5 and layer 4 is that the layer 5 manages the context of the conversation, such as the login credentials (cookies) on a website, and the layer 4 (TCP) is simply the channel, is the pipe where the bytes are sent.

This layer persist, like a cookie on the server.

Layer 4 -> Deliver data reliably
Layer 5 -> Maintain context of communication

##### 4 -> Transport layer
It basically is the pipe where data is sent, it is responsible for stablishing the connection via the three way handshake, essential for scanning and getting intel about ports.

##### 3 -> Network layer
Internet Protocol in action, responsible for visualizing the sender and receiver via the address, routing, packet fragmentation (so we have a tcp fragmentation and a packet fragmentation), it wraps TCP/UDP segment into an IP packet.

The next layers are basically dealing with MAC addresses and NIC, very low level for us (right now).


#### Network layer
Now, from the TCP/IP model, the network layer has the next common protocols:
- IPv4 / IPv6
- IPSec  => it encrypts ALL the packets, but it is hard to configure, and not NAT friendly, not common in corporate environments
- IGMP (Internet Group Management Protocol) => It allows the configuration of multicast messages in a IPv4. 
-  ICMP (Internet Control Message Protocol) => Used by network devices such as routers to send a message error, communicating info about the error.
_Note ->_ ICMP and IGMP does not use any transport layer protocol.
IGMP is not very common in the wild, maybe in coprorates where a lot of ppl needs to receive the same data, such as a Zoom call.

ICMP is used in `nmap` (to detect host availability) or `ping`.
So, with nmap, we could use ICMP to do stealth scans.

- RIP (Routing Information Protocol)=>  A protocol where routers share information about their routing tables to improve and find the shortest path.
- OSPF (Open Shortest Path First) => Uses the algorithm Dijsktra for finding the shortest path.

### [[IPv4 Addresses]]

#### [[MAC addresses]]

#### [[IPv6 Addresses]]

#### [[Common Protocols]]

#### [[Virtual Private Networks]]
