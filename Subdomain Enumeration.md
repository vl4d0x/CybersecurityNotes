We will learn about three main subdomain enumeration techniques:
- OSINT
- Brute Force
- Virtual Host

### OSINT 
#### CT logs
We will use the CT Logs to look for possible subdomains.
This is a passive reconnaissance technique.

This is how CT logs work:
When an administrator asks for a certificate, to Let's Encrypt, for example, Let's Encrypt will send a copy of the certificate to crt.sh

So, each time an administrator asks for a certificate, it will be public.

You would think, well, then where is the need for brute-force or another techniques?

1. The admin can buy _wildcard certificate_, which tells "subdomain exists".
2. If a site doesn't use encryption, of course (like with http instead of https)
3. Self-signed certificates. They create they're own 

#### Search engines
