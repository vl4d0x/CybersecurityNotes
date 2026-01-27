Once we discovered a way to execute code to the server,website ,whatever, the next step is to win us a _shell_.
This shell is called _Reverse shell_. The victim send us a shell.

A _Bind shell_ is when we put the victim machine to listen from a port, and we send data (firewalls probably block this)

The vulnerability is called => **Remote Code Execution (RCE) vulnerability**

It is very cool because the victim sends the connection request and we as the attackers receive the connection. So most firewalls won't protect this connection ;3
### Tools
#### Netcat
We can use it to receive a bind shell from a port of the server.
A reverse shell from netcat is very unstable, but we'll learn techniques to make it more stable.
[[Netcat reverse shell]]


#### Socat
Netcat with steroids. Does what netcat does and more, but the main problem is that it has to be installed, it is not installed by default.
[[Socat reverse shell]]


[[Common Shell Payloads]]


#### Metasploit's /multi/handler
Basically a smart, protocol-aware, and payload-aware listener.

#### Metasploit's Msfvenom
Similar to /multi/handler but it built to send general payloads, not just reverse shells.

### Repositories with reverse shells
https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master

https://pentestmonkey.net/cheat-sheet/shells/reverse-shell-cheat-sheet


#### Reverse shell vs Bind shell
Reverse shell:
- We can evade firewall rules
- We may have problems if we're not on the same network.





