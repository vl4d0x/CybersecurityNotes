Because the kernel has to manage memory during a context switch, it has a complex job of memory  management.
Its job is complex because it has to complete the next tasks:
- The kernel must have its own private area in memory, the users cannot access to this area.
- Each user process has its own area of memory.
- One user process may not access the private memory of another process.
- User processes can share memory.
- Some memory of user processes can be read-only.
- The system can use more memory than it physically can, using the disk space (swapping).

##### Virtual memory
Fortunately for the kernel, the RAM has a _Management Memory Unit_ that enables a memory access scheme called _virtual memory_.

When using virtual memory, a process does not access to memory directly with the physical address in RAM.
Instead, the kernel sets up each process to act as if it had an entire machine to itself.

When the process wants to access memory, the MMU acts as a translator from its "delusion" of an entire system to the actual real physical address.
The MMU intercepts the access and uses a memory address map to translate.

The kernel must still initialize and alter between this memory address map.
For example, during a context switch, the kernel has to change the map from the outgoing process to the incoming process.

The implementation of a memory address map is called _page table_.