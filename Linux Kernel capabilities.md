The linux kernel, since the version 2.2 included some special permissions to files.
This permissions are more granular, allowing specific actions to files, instead of the basic root or non-root permissions.

So, even if the suid or sgid is not in the permissions bit, it can be set in the capabilities, or another important permission.

Some of the capabilites permissions a file can have are these:
![[Pasted image 20250705093109.png]]

Back in the 1999 this capabilities where exclusively to processes, now u can use them in files too.


##### getcap
Use this tool to see the capabilities of a file

##### setcap
Used to set capabilities to archives
Syntax:
setcap capability_name=+ep /ruta/archivo
e+g -> significa que se aplicara tanto al usuario efectivo como al permitido.
capability_name -> the ones in the previous section, remember to use lowercase.

##### Deleting capability
Simply use setcap with -r argument
Example:
setcap -r /ruta/archive
