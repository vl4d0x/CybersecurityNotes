We can categorize an operating system depending on the amount of general purpose processors it has.

#### Single processor Systems
The _core_ of a  CPU is the part which executes instructions from the instruction set, and storing data in the registers.
We call this processor (the main processor) a general purpose processor.

##### Device specific processor
Device controllers (such as a keyboard, a disk or a mouse) also have a processor, it is a _device-specific processor_.
This specific processors do not run processes, just run a limited specific amount of instructions.
Sometimes they're managed by the operating system, it tells them what to do and monitor their work.
And in other cases, the processors work autonomously and the OS can't interact with them.

So, a single processor system is a system with only one general purpose processor.
It doesn't matter how many device-specific processors it has.


#### Multiprocessor Systems
The system has two or more processors (each with minimum a single CPU).
The processors share the computer bus and sometimes the clock, memory and peripheral devices.
