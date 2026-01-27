It resolves the domain name.
And we can tell the specific dns record we want to query, for example A (for ipv4), mx for mailing exchange, txt for text, etc.

##### Syntax
`nslookup DOMAIN_NAME`

`nslookup OPTIONS DOMAIN_NAME DNS_SERVER`
The most common option:
-type=A
Or the request to the dns server

#### Important intel
##### Different IP addresses
When we perform the resolution, we may have more than one IP Address, this means, more than one server.
If we have auth, we can search for vuln in each server 

If there are different servers, it is important to pentest each of them, maybe one of them is out-dated.

This different IP addresses can be reverse proxies or CDN servers (Which are basically cache servers from Cloudflare an similars).

Different IP addresses may mean that they are using containers technologies such as kubernetes.

_If we find the REAL IP address, we are able to perform port scanning (Super valuable) and  hence, real OS and service exploitation. We can communicate directly to the machine_
Note -> Sometimes even if we find the real IP address, the cloudflare configuration can be well or miss configured, so, if it is miss configured, we will be able to communicate with the server!

