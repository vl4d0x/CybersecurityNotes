Note -> All this stuff works for _wired_ connections, the sniffing in _wireless_ connections is a completely and vast world (The packet analysis is almost the same tho).

Tapping or sniffing into the wire is the process of placing the packet sniffer into the correct physical position.

That's all.

The book says that sometimes _sniffing the wire_ is more difficult than analyze the network traffic!

The challenge with this is that sometimes too many hardware devices are used in a network.
The main devices we will deal with are: Routers, Switches and hubs.
We must understand what the hell they do in order to do a correct sniffing the wire.

#### Promiscuous mode
We need a NIC that supports promiscuous mode driver.

Since ARP uses a broadcast message, we can use this as a starting point for sniffing.
Promiscuous mode is very useful for broadcast messages.

_Remeber ->_ We want to analyze _every_ packet in the network, this is the main goal of sniffing the wire.

### Sniffing around hubs
Sniffing around a network with hubs is a dream for packet analysits.
Because it only supports broadcast messages!!

All we have to do is to connect to a port in the hub and place the sniffing software.

Unfortunately, hubs are rarely seen in a network hehe.

### Sniffing in a Switched environment
Obviously, we have only a visibility of all broadcast messages (such as an ARP request) and messages addressed to our machine :/

There are four primary ways to capture traffic from a target device in a switched network

#### Port mirroring
Or _port spanning_, perhaps the easiest way for sniffing in a switching network.

You must have access to the cli or web-management interface of the switch on which the computer is located.
Also the switch must support port mirroring.

Port mirroring feature allows to copy all the raw data it sends into another port, literally it mirrors the data.
We place the sniffing software there and that's pretty much everything.

The only thing to consider is the next one:
Some routers allow mirroring different ports into one destination port.
If you mirror 23 ports, for example, each with a bandwidth of 100Mbps, the destination port will have a flow of 4600Mbps (because of dualplex).

#### Hubbing out
Basically, placing a hub between communications, this way the hub will distribute the packets into the real computer destination and you.

Easy if you  own the hardware.

Remember the hub will need another source of power, which is difficult to get sometimes.

Sometimes some vendors sell low-level switches as hubs, when they are not hubs, so  write this down.

#### Using a tap
A network _tap_ is hardware that you can place between to devices to your system in order to sniff the network.

This highly more recommended than a hub, this hardware is created for this purpose, network analysis.

There are two types of taps:
- aggregated
- nonaggregated
the difference is the amount of ports, aggregated with 4 and non with 3.

Aggregated allows bidirectional communication and sniffing.
Nonaggregared has one port for communication from the computer to the switch and from the switch to the router.

#### ARP cache poisoning
##### ARP recap
Switches and local sending data operate in layer 2, so the header to send the data will need the MAC address.
If the local computee doesn't know the MAC address of some computer, it will get it with the ARP (Address Resolution Protocol).

The ARP process, for ethernet networks, begins when one computer wants to communicate with another. The transmitting computer first checks its ARP cache to know if it knows the MAC address of the system it wants to communicate, a MAC address associated with the destination IP address.

If not, it sends a broadcast ARP request, to FF:FF:FF:FF:FF:FF.

And it basically says, which IP address owns the XX:XX:XX:XX:XX MAC address?
When the correct computer receives this information, it responds with its MAC address via a ARP reply.




