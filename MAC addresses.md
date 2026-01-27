Each host in a network has its own MAC address, _48 bit (6 octets)_ , represented in hexadecimal format. There are several standards for the MAC address:

- Ethernet (IEEE 802.3)
- Bluetooth (IEEE 802.15)
- WLAN (IEEE 802.11)

So, the _MAC address_ is basically the physical address.

Now, how does the MAC addresss interacts with the internet??

### ARP (Address resolution Protocol)
When we want to access to a machine outside our subnet, the machine first tries to access to a determined IP via the subnet, which won't work.

Next, the machine who wants to communicate needs a MAC address for packaging its frames, but it does not have to be the destiny address, but the _router's MAC address_, for this purpose, if the machine does not know which is the default gateway of the subnet, it sends an ARP request, saying, who has the MAC address of `the desired IP`?? The router answers with its own MAC address. 

So, ARP is used for _local_ IP to MAC resolution.

