If we have a single network, and want to communicate devices inside this network _MAC_ is sufficient.

When we want to communicate networks between them, we need _IP addressing_ (the network will use both addresses tho).

#### IPv4 Structure
It consists of a 32 bit binary number.
It is combined into 4 bytes, consisting of 8 bit groups (octets),  ranging from 0 - 255.

| Notation | Presentation                            |
| -------- | --------------------------------------- |
| Binary   | 0111 1111.0000 0000.0000 0000.0000 0001 |
| Decimal  | 127.0.0.1                               |

Each _NIC_ receives an IP address.

The IPv4 format allows 4 billion unique addresses. The IP address is divided into a _host part_ and a _network part_.

##### Network part and Host part
Basically, network part is the street name, host part is the number of the house.

This is done via subnetting.
Basically, divide the IP addressing

For example
We say, the first 16 bits are the subnet mask and is 255.255.0.0, this is the network part, and the IP address is 255.255.3.4, the .3.4 would be the host part!
The range of this subnet mask will be from 255.255.1.1 to 255.255.255.254

##### Subnet mask
This has the form of an IP address, it can only have 255 or 0 values, used for describe the scope of the mask, for example
_Subnetmask ->_ 255.255.255.0 (The network part is the first 3 octets).
_IP address ->_ 192.0.0.2, The subnet is 192.0.0.0, the host part is .2 (We can only have one octet).
So we would have 254 addresses available + 2 (We also have the _broadcast address_ and the _default gateway_ which is basically the router).

##### CIDR (Classes Inter-domain Routing)
Basically the range of the subnet mask
Example -> 
- IPv4 Address: `192.168.10.39`
- Subnet mask: `255.255.255.0`
- CIDR: `192.168.10.39/24`

### Subneting (translate and understand subneting)
We need to know how to translate subnets, because it's important for scanning (effective scanning, even if you missunderstand something, you could be scanning in sites you don't have permission, and have legal troubles)


We need (and learn) to be able to identify:
- Network address
- Broadcast address
- First host
- Last host
- Number of hosts


#### Subnet mask
The subnet mask tells us which bits _cannot be changed_, they're fixed, will be like the name of the street.

If we set all the bits int he host part into 0, we get the _network address_
If we set all the bits in the host part to 1, we get the _broadcast address_
Amount of host available = 2^host-bits

#### Subneting into smaller networks
Given a subnet, maybe we are asked to subnet the network into smaller networks.

We need to divide the total of available hosts into  the amount of subnets we want.

First, we increase the _CIDR_ in the necessary bits, so each subnet will have the amount of the divided hosts (for example, if we had 64 hosts and want to divide it into 4 subnets, we need to have 64/4 = 16 for each subnet).

That way we have the first subnet, we simply fix two more bits (in this case), now we simply have to add the quantity of required hosts for each subnet to our first subnet, and repeat another 2 times.

