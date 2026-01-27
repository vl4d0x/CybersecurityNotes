Is a request and response protocol.

It is a protocol (RFC 954) used to provide information about services to users.

So it is a service, such as dns or dhcp!

Whois use the port 43.

### Registry vs Registrar
Registry is basically the organisation that manages the TLD (The suffix like .com or .org) dns and whois servers.
So when we perform a whois request, if it is to an important domain, such as .org or .mx, .us
We perform the request to the registry

Registrar is the middleman between the registry and normal users, such as the owner of a random shop
So, if the registrar is GoDaddy, then GoDaddy manages the whois request.

##### Is it really passive?
Yes, because you do not touch the server directly.
You ask to a third party.

But, it could be dangerous, if there is cooperation, with an order from the law.
Very specific.

If you want to be stealthy, you must use tools and strategies for all the stuff you perform, even a whois request.

But for normal recon in a pentest, don't worry about this.

#### Useful information
- Registrar
- Contact info of registrant: Name, organisation, address, phone, etc. it may be hidden
- Creation, update, and expiration dates.
- Name server: Which server to ask to resolve the domain name?

##### Syntax
`whois [DOMAIN NAME]`

ez

#### Important intel in a whois response
- Information for social engineering
- Consider an attack to a specific area, such as an email server. Or even a DNS server (Only if we have the auth to do so)

Cloudflare offers good security, so knowing the IP address of a server, and protection to DDos attacks.

We can know if a system has its own dns servers.

### Most important intel from a whois response
Get a general context of the target
-> Nameserver patterns, maybe we can discover other servers with similar names
-> Registrar choice, they use cloudflare or similar services?
-> Possible reachable services, maybe we can  reach them and exploit them.
