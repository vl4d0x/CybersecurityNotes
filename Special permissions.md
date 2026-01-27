##### Sticky bit
The stickybit in a directory means, even if a user has w permission in a directory, he cannot erase a file/directory or rename it.

###### Syntax
chmod +t directory
o
chmod 1775 directory

Si se aplica a un archivo significa que el archivo sera ejecutado varias veces y deberia de ser almacenado en la particion swap.


##### Octal form in suid, sgid, and sticky bit 
The suid is a s bit in the x space (it means, you can execute it, with suid/sgid permissions).
The form is the next one, is a number between 1-7, such as a regular permission digit.
The first bit belongs to suid, sgid and sticky bit respectively.
So you just have to make the conversion just like with the permissions, and add it before the number of the regular permissions.

#### lsattr
With this command, we can list the attributes of a file.
This _attributes_ are metadata.

#### chattr
Is used to change the extended attribute of a file or directory, 

##### syntax
sudo chattr -V +a file
a=the flag we are going to list
You can change + to - to remove the attribute
Uses verbose (-V)

##### flags (attributes)
-a -> append only. It can be only opened to be appended.
-c -> compressed. Enable fs-level compression for the file
-i -> immutable, cannot be modified, deleted, moved, nothing, not even by root, if you want to do it you have to remove the flag.
-j -> data journaling, some special feature of ext3 and ext4 for writing logs in a file before doing them, it prevents crashes and stuff.
-m -> no compression. Disable fs-level compression
-A -> no atime update. The file's atime will not be modified.
-C -> no copy on write


#### [[Linux Kernel capabilities]]
