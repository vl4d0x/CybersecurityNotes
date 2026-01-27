It filters data depending on rules.

### Types of firewalls
#### Stateless firewall
It just follow rules, checks if the packet accomplish the condition and filters data.
It does't matter if the same source had sent bad probes before, it will treat next packets as new ones.

#### Stateful firewall
It also filters packets with rules.
It keeps track of previous accepted an denied packets from specific sources.
For well behaviour sources it won't filter data anymore, and for bad ones, maybe it won't accept any incoming data.

#### Proxy firewalls or Application-layer firewalls
Unlike the previous two, it can inspect the content of the packets.

Acts as an _intermediary_ between the private network and the internet.
Provides anonymous to users on the network of they're real ip.
It has TLS/SSL decryption abilities, so it can decrypt and analyse data. Crazy.
#### Next-gen firewalls
With complex algorithms.
It can filter data with common threats databases.
Also with TLS/SSL decryption

### Firewall rule
Every rule has the next attributes:
- Source address
- Destination address
- Port
- Protocol
- Action (deny, accept)
- Direction (from network to outbound or from inbound to the internet)

#### Types of actions
Three:
- Allow
- Deny
- Forward -> Redirects traffic to specific attributes to a specific ip address.
#### Directions
- Inbound -> All incoming traffic to the network.
- Outbound -> From the network to the outside.



