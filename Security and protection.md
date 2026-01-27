If a computer has multiple users using the system at the same time, it must be a correct management and permissions of the resources and data of the system.

For example, memory-addressing hardware ensures a process can only write and read data in its owning space in memory.

The timer, ensures, the process gives back control when its time slice is finished.

Device-control registers are not accessible to users, so the access to various peripheral devices are protected.

_Protection_, then is a mechanism for controlling access of processes or users to the resources defined by the computer system.
This area is responsible of having a healthy system, with good communication and well functioning.

_Security_ is in charge of defending a system from internal and external attacks.

Security and protection require that the operating system must be able to distinguish among all of its users. Most operating systems maintain a list of user names and associated _user identifier (UID)_. In windows, this is a _security ID (SID)_.
These numerical IDs are unique, one per user.
That user ID is associated with all of the user's processes and threads.
When a UID needs to be read by a user it is translated into the user name, via the user name list.

There exist _group identifiers_, which allows a set of users the permissions to do some operation in certain files or processes. 
Maybe you are owner of one process, but you want to give access to a set of users to read the content of the file, not writing. You can give reading permissions to a group identifier.

Sometimes, a user must need to _escalate privileges_ to gain extra permission to perform a certain activity.
In UNIX systems, the setuid attribute allows a user to run a program using the uid of the owner of the process (So it can be run). The process runs with this _effective UID_, until it turns off the extra privileges or it terminates.

