usage related with [[Nmap]]

The _Swiss Army knife of networking_

It is a Netcat-like, not the original one, this is the nmap version.

##### Key features
- _Network connectivity ->_  Establishes TCP an UDP connections to verify connection in a specific port. You can manually send/receive data.
- _File transfer_ 
- _Port scanning_
- _Remote access ->_ Can be used to create basic remote shell or provide backdoor access between systems.
- _Debugging ->_ Debug services such as HTTP by manually inspect and send raw data.
- _Scripting all this stuff_

Netcat works or can work as a client and as a server (listening in ports)

#### Ncat basic usage
Ncat can work in two modes: Connection mode, where you stablish a connection (I think is TCP) or it simply sends UDP datagrams.
Listening mode, where we wait for an incomming connection (or data receipt like a UDP message).

_NOTE ->_ By  defaut ncat use TCP, for using udp, we need to add the flag `--udp`.
##### Connect mode
`ncat <host> [<port>]`

- `host` -> a hostname or an IP address

##### Listen mode
same as connect mode, adding -l flag
`ncat -l [<host>] [<port>]`
