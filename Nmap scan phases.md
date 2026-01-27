See:
-    [[Host Discovery or Ping Scanning]]
### Script pre-scanning
The custom scripts you can use in nmap, no script is used if it is not specified with `--script` or `  -sC` flag

### Target enumeration
Nmap targets all the hosts it will scan, it can be an IP address(es), an IP address range with CIDR or subnet mask, or a combination of host DNS names
We can give Nmap a specified IP address, a range with CIDR notation, with subnetmask, or even let Nmap decide.

If we want to only print the targets and do not proceed with the scan, we need to use the flags:
`-sL -n` -> It means: List scan targets with no reverse-DNS resolution.

### Host discovery
Network scan starts by discovering which hosts are active or online. If they're online, it worth a deeper scan.

This process is also called _ping scanning_.
Nmap offers different host discovery techiques, such as:
- Quick ARP requests to elaborate TCP, ICMP and other types of probes.

This option is default, but we can skip it if we know all devices are active with the flag `-Pn` (no ping)

To stop in this phase, add the flag `-sn -n`

### Reverse DNS resolution
Once Nmap determined which hosts to scan (its IPs) 
It looks up to all the reverse DNS (basically the hostname)

Sometimes the hostname provides clues to its function.

To skip DNS resolution (And only show IP addresses) -> `-n`

To resolve all IP targets -> `-R`

### Port scanning!
This is the core utility of Nmap.

Probes are sent to specified ports, and classified depending on the response:
- open
- closed
- filtered

To skip this phase -> `-sn`

### Version detection
When a port is open, it sends thousands of probes, and depending on a huge database, it determines the version. The database contains different signatures and its possible version.

Version detection enable -> `-sV`

### OS detection
Again, differet OS manage network stuff in different ways, so depending on responses, it matches into a possible OS.
Nmap is an absolutely crazy tool! wtf

OS detection enable -> `-O`

### Traceroute
We see each router our packet hops to get into the desired host.

Traceroute ussually use another round of reverse-DNS resolution for the intermediate discovery phases.

Traceroute enable -> `--traceroute`

### Output
Nmap collects all the information it obtained and writes it into a file or the command line.

It has different formats.
The default, and used in the book, is the human-readable format.
But it can be in a XML-based format, or other formats like grepeable.

Nmap do this phase or cycle multiple times, it performs the cycle for one group of IPs, creates the output of this group, and then it continue to the other group!



### Script scanning
This is the post scan script, commonly used to search for common vulnerabilities or advanced and specific stuff.

Scripts are written in lua with the NSE.

