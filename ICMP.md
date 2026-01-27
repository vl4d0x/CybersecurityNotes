_Internet Control Message Protocol_, is a protocol used in the internet to communicate between devices, it is used to send _error reporting_ and _status information_. 

### ICMP requests
A request is a message sent to another device to request information or perform a specific action.
An example of a ICMP request is a _ping request_, which tests the connectivity between two devices.
The other device responds with a _ping reply_ answer.

### ICMP message
A reply, it can be a ping reply, or errors reply such as _destination unreachable_, _time exceeded_ messages.

There exist ICMPv4 and ICMPv6 which are not compatible

#### Common requests
- Echo request -> This message tests weather a device is reachable on the network, it expects to receive an echo reply message. For example traceroute always sends ICMP requests.
- Timestamp request -> This message determines the time on each remote device.
- Address Mask Request -> This message is used to request the subnet mask of a device. _(obsolete)_

#### Common messages
- Echo reply -> This message is sent in response to an echo request message.
- Destination unreachable -> This message is sent when a device cannot deliver a packet into its destination.
- Redirection -> It is sent to inform a device that it should send its packets to a different router.
- Time exceeded -> When the packet has taken too long to reach its destination.
- Parameter problem -> When there is a problem with the package header.
- Source quench -> This message is sent when a device receives packets and cannot keep up, so it slows down the flow of packets.

