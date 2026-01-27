Process management describes the starting, pausing, resuming and terminating of processes.

The complex thing in this management is how processes use CPU in its normal course of operation

On any modern operating system, different processes (hence programs), seems to run simultaneously, but that's not accurate, they are not running and the _exact_ time.

In a single core processor:
Each process use the CPU for a small fraction of second, and then it gives control to another process.
This action, giving control to another process, is called a _context switch_.
Each piece of time-- called _time slice_-- gives the process enough computation to the process (many times, it only takes one time slice to a process to terminate).

It gives an illusion that different applications run simultaneously, but they run in a serial way. (This capability is called _multitasking_).

#### Context switch in action
Let's imagine a process is running in user mode, and its time slice is time up (And then, another process need to be handled).

1. The CPU interrupts the process based on an internal timer, switches into kernel mode, and gives control back to kernel.
2. The kernel saves the current state of the CPU and memory.
3. The kernel performs any necessary tasks needed when the previous process was executing (such as collecting data from I/O devices like a keyboard).
4. Now, the kernel is ready to let another process run. The kernel analyzes the list of ready to run and chooses one.
5. The kernel prepares memory and CPU for this new process.
6. The kernel tells the CPU the long of the time slice for the new process.
7. The kernel switches back the CPU into user mode and the CPU continues with the previous process.

In the case of a multi-CPU system is a little bit more complex.
qg
