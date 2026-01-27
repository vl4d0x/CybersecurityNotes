Promiscuous mode is a mode for NICs and Wireless NICs, that causes the controller to send _all_ the frames it receives instead of only the ones that are for him to the CPU.

This way, you can see frames that are not for you, but someone in the same network.

Obviously, this could be done for malicious stuff, so a way to detect computers in promiscuous mode is that you send an IP ping (ICMP echo request) with the correct IP address and a wrong MAC address, if it accepts the packet, well it is in promiscuous mode.