An operating system is a _resource manager basically_.
It manages the system's CPU, memory free space, file-storage space, and I/O devices that the OS must manage.

##### Process Management
A program in execution is a process.
A compiler is a process, a word-processor is a process.

Later in chapter 3, we will learn about _system calls_, which allows us to create sub processes to execute concurrently.

###### Differences between process and program
A program is a _passive entity_, such as the content allocated in a disk.
A process is an _active entity_.

A single-threaded program has one _program counter_ specifying the next instruction to execute.
In this single-threaded program, each instruction is executed in a sequential way until the process completes.
Even tough two processes are associated with one single program, they are nevertheless considered two separated execution sequences.

In a multi-threaded process has multiple program counters, each with a sequence of executions.
-.

_A process is the unit of work in a system_.
A system consist of a collection of processes, some of them OS (system processes) processes, and some of them user processes.

The operating system is responsible of the next activities related with process management:
- Creating and deleting both user and system processes.
- Scheduling processes and threads on the CPUs.
- Suspending and resuming processes.
- Providing mechanisms for process synchronization.
- Providing mechanisms for process comunication.

##### Memory management
The main memory is central to the operation of a modern computer system.
Main memory is a large array of bytes.
Each byte has its own address.

Main memory is a fast repository for the CPU and I/O devices.
The CPU reads instructions from the main memory during the instruction fetch cycle and both read and write data from main memory during the data-fetch-cycle.

So, the main memory is the bridge between almost all communications, if the cpu wants to access to instructions in the disk, the disk must transfer the instructions to main memory first, and the cpu access to it.

We will have different programs loaded in memory, which the CPU will need to execute.
When we run multiple programs, this comes with the need of more main memory space, and more memory management.

The operating system is responsible of this tasks, talking about memory management:
- Keeping track of which parts of memory are currently being used and which processes is using them.
- Allocating and deallocating memory space as needed.
- Deciding which processes (or parts of processes) and data to move into and out of memory.
-.
We skipped details about mass storage and file system management.

##### Cache management.
Information is usually kept in some part of main memory. As it is used, it is copied into a faster memory, the _cache_, it is temporary memory.
When we want to access to information, we firstly check if it is in cache, if it is not, then we check on main memory.

![[Pasted image 20250531153138.png ]]

There are some hardware-managed caches, and os managed caches, we only concern about the latter.

So, if we have an integer A in a file, and we want to increment the value of this integer, we perform an I/O operation from the secondary memory to main memory, then it is written into cache, and then into registers, once the information is in the registers, we perform the operation in the integer.

There's a problem with cache and multiprocessing, we must have the most recent update of some value, such as the integer A in all processors, in case we want to use it.
But this is usually a hardware problem. This is called _cache coherency_.


##### I/O System management
One of the tasks of the operating system is to hide peculiarities of specific hardware from user.
For example, in unix systems, this peculiarities are hided via the _I/O subsystem_.
The I/O subsystem consists of several components:
- A memory-management component that includes buffering, caching, and spooling.
- A general device-driver interface.
- Drivers for specific hardware-devices.
Only the device driver knows the peculiarities of the device it is assigned.
