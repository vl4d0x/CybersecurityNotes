_Packet sniffing_ or _protocol analysis_ describes the process of capturing and intercepting live data as it flows through a network, in order to understand what's happening on the network.

That's what we're going to learn, I think it is useful for cybersecurity, understand the packet level, the IP level.
I think we also will touch TCP stuff, transport layer stuff.

Packet Analysis may help for the following:
- Understanding network characteristics
- Learning who is in the network (Essential, I think)
- Determining who or what is utilizing available bandwidth
- Identifying peak network usage times
- Identifying possible attacks or malicious activity
- Finding unsecured and bloated applications

#### Packet-sniffing programs
We mostly use Wireshark  (user-friendly, GUI, and advanced options for analysis), tcpdump (unix systems, cli only, doesn't have advanced features, lightweight, more raw I understood)


#### How packet sniffers work:
3 steps:
- Collection: The packet sniffer collects _raw data_ from the wire using [[Promiscuous mode (For packet sniffing)]] .
- Conversion:  Captured binary data is converted into a readable form. This is were most advanced cli packet sniffers stop!
- Analysis: Specific features about the protocols and its units.

The book covered the basics about networks but I think I know the basics, we just need to recall about IP addresses and subnetting.


### [[Sniffing the wire]]


