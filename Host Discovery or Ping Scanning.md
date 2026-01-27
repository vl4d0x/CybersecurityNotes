One of the very first steps in reconnaissance is to reduce in a huge way the set of IP ranges into a list of active or interesting hosts.

Depending on the purpose, we can use different techniques for ping scanning. A pentester may use different scanning and proving for evading firewalls

We can perform a series of special probes, extra to the ICMP echoes, such as TCP or UDP probes.

### Host Discovery
The syntax is very easy:
_Anything that is not a flag (or an option) is treated as a target host specification!!!_
A baby syntax

#### Selecting the targets 
##### CIDR notation 
If we want to scan a whole network, or a specific subnet, nmap supports CIDR notation.
`nmap 10.0.2.0/24`

##### Range notation
We can specify the range by a intuitive way:
`nmap 10.0.0-254.2-190`
We give the ranges of the octets.

##### Input form List (-iL)
This way of selecting the targets is by giving a file.
The format is baby too, it only has to be separated by space(s), tabs or newlines

##### Excluding Targets (--exclude, --excludefile <filename)
Targets to exclude.
The syntax is weird with commas, so try to use the excludefile flag.
##### Watch scanning list (-sL -n)
This flag is to list all the ip that will be scanned.
There is no scan performed yet.
..

### [[Finding an organisation's IP address]]



