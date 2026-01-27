Every time a driver wants to send information, it performs an interrupt.

Physically, an interrupt is sent by sending a signal to the cpu.

Interrupts are key for the understanding of how an OS works

When an interrupt is sent, the CPU _immediately stops_ doing what it was doing, and transfers execution to a fixed location.
This fixed location is a "pointer", which includes the starting address of where the service needed to be executed is located.

When it completes the interrupt service routine, it continue with the interrupted execution.

Interrupts are important for a computer architecture.

Each computer design has its own interrupt design, but they have common functions.

If the interrupt needs to change the CPU state (for example, changing the registers value), it needs to save the state (in main memory I guess), overwrite state, and when the Interrupt task is performed, rewrite previous data.
##### Interrupt  vector
Some tasks which require interrupts are used very frequently, so there exist an _array of pointers_ to the address of certain tasks (such as read a letter from keyboard)	

##### Software and Hardware Interrupts
There are two types of interrupts:
- Hardware interrupts (Such as a NIC, a keyboard, or a mouse interrupt)
- Software interrupt (Used by the same software, commonly to call _systemcalls_)

-> You can call an interrupt in assambly with the command INT

##### Implementation
To visualize _interrupt vectors_ in linux, concatenate, or visualize the file /proc/interrupts file

It will look something like this:
![[Pasted image 20250325095447.png]]

Each number in the first column is a pointer, which redirects to a certain interrupt (The most common ones, are at the beginning numbers).

Each CPU hardware has an _interrupt request line_, which is a wire connected to the cpu.
It is always sensing if there is an interrupt needed to be handled.

The *interrupt handler routine*, or the _Interrupt Service Routine (ISR)_ consists of the following processes:
1. The CPU detects an interrupt.
2. The CPU saves the current state of the process it was working in.
3. CPU visualizes the cause of the interruption, executes the necessary tasks.
4. Performs a state restore.
5. Executes a _return_from_interrupt_ to return the control of the previous process.

We say the controller of a device (such as a keyboard controller) _raises_ an interrupt when it receives the signal in the IRL.
Each device controller has a Interrupt handler!

The CPU _catches_ the interrupt and _dispatches_ it to the interrupt handler, and the handler 

![[Pasted image 20250325104421.png]]
