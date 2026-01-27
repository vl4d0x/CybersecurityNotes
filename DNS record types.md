The different types of record is basically the instruction the dns server will perform:

- _A records_ -> IPv4 addresses
- _AAAA records_ -> IPv6 addresses
- _CNAMES_ -> Creating aliasses
- _MX_ -> Email routing
- _NS_-> Gives us the Authorative Server
- 

#### 4 DNS servers

##### DNS recursor or Recursive Resolver
It is the middleman between the client and the dns server, if the resolution is cached, well it just returns the IP address, if not, it will make queries to the root nameserver, tld server and lastly to the Authorative server.
At the end, the authorative server sends the correct IP and the recursor send it to the client.

##### DNS root server
Basically it redirects to another server, the TLD server, corresponding to the extension (.mx, .org, .com etc).
There are 13 root servers to each dns recursor.

##### TLD server
Here are the specific domain servers with its extension, for example, all the .org extensions

It redirects to the authorative DNS server

##### Authorative Server
Where the IPs, the resolutions are allocated.


### NS records in reconnaissance
We can know which DNS provider the target use (Cloudflare, for example).

If they use split-horizon DNS (Different resolutions for internal and externals ips)

AXFR leaks -> I think this works in a dns sever on a corpo, not an internet dns. Basically it gives you a list with all the dns resolution, allowing you to have a map of the network.
Reconnaissance.
