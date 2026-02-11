Basically, when we interact with `/dev/tcp/address/port` we interact with a _socket_.

A socket is basically an interface for writing and reading from two end points.
It is a type of fd, and is awesome because the linux kernel treats this connection as a file, so we can write and read from this file descriptor. cool

