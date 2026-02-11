A file descriptor is a process-unique _identifier_ for a file (or another resource such as stdin, stdout, stderr, a pipe or a network socket).

fd are part of POSIX API, each unix process (except some daemons) should have at least 3 fd, the stdin, stdout and stderr.

###### Global file table
Each process has one fd table, which is an array, each index is a fd.
Each fd points to a certain value in the _global file table_

###### System-wide file table
This is a kernel data structure that holds metadata about all open files, such as their location, access mode(such as O_WRONLY).
It has a pointer to the inode table.

###### System-wide inode table
The _inode_ (index node) is a data structure that holds metadata about a file, such as its size, permissions, ownership, timestamps, and pointers to the data blocks on the disk.
This is basically the file. (Well, a pointer to the real data)

![[Pasted image 20250704211025.png]]

##### Syntax
We will use >& for the syntax, for redirection.
You can imagine it as this: 
(don't pay attention to the dot xd)
.>&y
y = Where you want to redirect, the stdout

If you do not specify a number, then it will refer to stdin or stdout respectively.
`>` redirect stdout
`<` redirect stdin
to certain fd, of course

###### Explicit syntax
Syntax for copying a fd:
exec x>&y
x = new or existent fd
y = the fd that is going to be copied to x

Note -> If you add a '-' at the end of the command, you close the y fd too.

Syntax for closing a fd:
exec x>&-
x = the fd you want to close


