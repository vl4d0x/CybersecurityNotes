
_Iodine_ software allows us to tunnel IPv4 data through a network via a DNS server. 
This is useful, for example, when a network is firewalled but allows DNS queries.

#### OOB data exfiltration
We buy a domain name service, so we will be registered in a tld server, and we provide two records, an ns record so when someone searchs for whatever.ourdomain.tld, it has to search it right there.

It is recursive, so first it solves the ns record, which the answer is our own dns server.

that's all.

### Dns exfiltration
_Out of Bounds Exfiltration technique (OOB)_
Is a technique to bypass a firewall and being able to communicate from an internal compromised host to the attacker's machine.

We need :
a compromised host, which will send the data.
An owned dns server.

So, we are going to send the desired text, the _loot_, inside the dns request, but in an encoded way.
Even if the firewall do not allow anything but dns request, we are able to send info via the dns request.

##### Usage
When the firewall do not allow us to communicate because port restriction, or if the data could be examined, such as in an http protocol.