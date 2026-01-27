To understand the whole and complex system of linux, we will use _abstraction_, which is a fancy way of ignore details and focus on essential stuff.

We will divide this different abstract components into layers, in which the higher it is, it is closer to the user, and as lower it is, it is closer to the hardware.

#### Layers
We will divide them in:
- User Processes
- Kernel
- Hardware

![[Pasted image 20250326080713.png]]

#### User and Kernel mode

##### Kernel mode
There's a critical way in how kernel and user processes run.
Code running in _kernel mode_ has unrestricted access to the hardware, such as CPU operations and memory cycles.
This is a powerful, but dangerous privilege, it allows a kernel process to crash the entire system.
The area that only kernel mode can access is called _kernel area_.

##### User mode
User mode, in the other hand, gives access to a (usually _quite small_) subset of memory and safe CPU operations.
_User space_ is the small area of main memory that user processes can access.

-> Note: User processes are not necessarily instructions the user do, a user process could be some background process a normie user doesn't know it exist.

An advantage of user space, is that is a _safely place_ to execute programs, if you make a mistake and the program crashes, the kernel can clean up the error and other user processes will execute fine.

In theory, a crazy user process can't cause serious damage in the system, but it depends on what you consider serious damage xd, as well as the privileges of the user process, because, inside user processes, there are some privileges, some actions that can be allowed and other processes can't perform them. 

#### Main memory
Just a bunch of bit arrays, where kernel and user processes are resided.

We'll often hear the term _state_, when talking about memory, processes, and kernel.
Strictly speaking, a state is just an array of bits. Such as 0010 or 1110.

But, considering a process can consist of millions of bits, we use abstraction to refer to them.
We might say "The process is waiting for input" instead of "The process is performing stage 2 of the startup".

-> Note: _Image_ is also refers to a physical array of bits.

#### Kernel
Nearly everything kernel does is related with main memory!
One of the kernel's tasks is to split memory into many subdivisions, and it must maintain each division with certain state information about each area.

Each process gets its own share of memory, and the kernel makes sure they stay in this area.

The kernel is in charge of managing tasks in 4 main system areas:
- _Processes ->_ Kernel is responsible of determining which processes are allowed to use the cpu.
- _Memory ->_ The kernel keeps track of all memory-- what is currently allocated to a particular process, what might be shared between processes and what is free.
- _Device drivers ->_ The kernel acts as the bridge between hardware (such as disk drives or a NIC) and processes.
- _System calls and support ->_ Processes normally use syscalls to communicate with the kernel.

