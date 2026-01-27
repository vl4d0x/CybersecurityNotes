IPv6 is the successor of the IPv4, but instead of 32 bits long, it is 128 bits long.

The prefix identifies the host and the network part.

In long term, IPv6 will replace completely IPv4.

IPv4 and IPv6 are compatible (_Dual stack_).

##### Advantages over IPv4
- Larger address space => There is no need of NAT, and a single device may be capable of have multiple IP addresses.
- Address Self-configuration (SLAAC)
- Multuple IPv6 addresses per interface
- Faster routing
- End-to-end encryption (IPSec) => bz there is no need of NAT
- Data packages up to 4GByte lol

In IPv6, _IPSec_ will be mandatory lol

There are three different types of IPv6 addresses:
- Unicast -> Addresses for a single interface
- Multicast -> Addresses for multuple interfaces, where all receive the same packet 
- ANycast -> Addresses for multiple interfaces, where only one of them recevices a packet.

The IPv6 address is 128 bits long, and divided into _8 blocks multiplied by 16 bits_, which is _4 hex numbers_.
So each block is 16 bits long.

All four numbers are separated by a `:` instead of a `.` like in IPv4.

The host part, the _interface identifier_ is formed by the 48-bit MAC address, which is translated into a 64-bit address.


