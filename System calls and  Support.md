There are other several kernel features available to user proceses! For example, _system calls (syscalls)_ perform specific tasks that a user process alone cannot do well or at all. For example, the act of opening, reading, and writing files all involve system calls. Syscalls are written in c.
##### Essential syscalls to start a new process 
-  _fork()_ -> When a process calls fork(), the kernel creates an almost identical copy of the process.  
-  _exec()_ -> When a process calls exec(program), the kernel simply starts program, replacing the current process. 
 ##### Starting a new process 
 _All_ user processes in a Linux system follows this step: 1. The current process creates a copy of itself using fork() (We will call this new process, the child process). 1. Then, this new process use exec(process) and replaces itself with the desired executable process. 

![[Pasted image 20250328141842.png]]



_Pseudodevices ->_ Virtual devices, they do not exist physically, but emulate a device, this provides an interface between user space and kernel.
For example, dev/null is useful to discard the input.
