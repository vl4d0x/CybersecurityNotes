#### User space
The user space is the area in RAM the kernel allocates for user processes.

Also called _userland_ is the collection of all spaces in memory that user processes use.

Most of the real action in a Linux system happens in user space.

We will categorize the user processes into three (not very accurate, but useful) levels or layers, the higher it is, the more complex the task is.
The processes might need other processes, in the same or a below layer.

The lower the process is, the closest to the kernel, and it performs a less complex service.

![[Pasted image 20250328170425.png]]


#### User
A Linus system, supports the traditional definition and use of a UNIX user.

-> A user is an entity that can run processes and own files.

A user is associated with a username.
However, the kernel doesn't identify users by its username, but with a numeric identifier called _userid_.

Users exist primarily to provide permissions and boundaries.

Every user-process has an _owner_, and processes are said to be run as the owner.

A user must be capable of terminate or modify each process he owns (with certain limits). But it can't interfere with other's process.

Users may own files and choose who can deal with them, read them, execute them, modify them, etc.

There are two kinds of users:
- Users own by human beings xd
- Users own by the system
The most important user is _root_, root can do whatever he wants with anyone processes.
Root is also known as _superuser_.
A person who uses root user is said to have _root access_, and is an _administrator_.

-> Root mode is dangerous because it lets you do whatever you want, even if you harm the system

-> Even though root is powerful, root runs in _user mode_, and not in _kernel mode_.

A _group_ is a set of users.