Just scanning can get you into jail XDDD
It can get us banned by our ISP too.

Be fucking carefull

Try to always get _written authorization_ to perform a scan from the network representatives.

It is difficult that a port scan result in legal problems, because there is no explicit law that says you cannot scan ports.

But an enterprise can send a report and the ISP may ban you.

If we decide, anyways to do a controversial scan, we must do it from a wireless provider or a commercial broadband.

_Sometimes even pinging a server is illegal_. So check the laws in mexico and from the company you want to scan.

The main point is to avoid annoying the target administrators.
Some recommendations are:

- Ensure we have permission to scan. If you have curiosity, just ask haha. You probably get a no by answer.
- Scan only what you need. Sysadmins won't notice if you only scan ports 80 in the machines, because port 80 receives a lot of request. Rather than if you scan all the 65535 ports! If you only want to know which hosts are on the system, do not perform a port scan. Do not scan a /16 CIDR (thousends of IPs) if a /24 works fine. Use a reasonable timing, use `-T polite` instead of `-T insane` or the default one. Avoid version detection too. Providing an `-sS` scan is more quiet than a `sT` scan, providing almost the same information.
- 

