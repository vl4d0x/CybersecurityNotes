### What is an operating system
An operating system is the bridge between the user and the hardware of a computer, so the user can execute programs in an efficient and convenient manner.

An operating system is _software_ which _manages_ hardware.

It also provides a basis for application programs. It helps programs we code to access hardware resources.

One of the tasks of an OS is to provide resources, such as CPU, memory, storage and I/O devices, to programs.

### 1.1 What Operating Systems do
We can separate a computer system into four components: hardware, operating system, application programs and user.

An OS doesn't perform any taks by itself, but it provides an _environment_ within other programs can do useful work, such as a word processor, a compiler, a spreadheet etc.
So, an operating system creates the environment.


To understand in a better way an operating system, we have to visualize it in two perspectives:
- User perspective
- System perspective

#### User view

![[Pasted image 20250305222626.png | 500]]
We can interact with the os, using a keyboard, mouse, or a touchscreen.

Some other computers (with OS) have no user interface, such as embedded systems, in a car for example, it turns on some lights to tell something, but we cannot interact with them directly.


#### System view
From the computer's point of view, the OS is the most intimately involved with the hardware.
In this context, we can see an OS as a _resource allocator_.
A computer program may have many resources that may be required to solve a problem: CPU time, memory space, storage space, I/O devices, and so on.

The OS acts as the manager for this resources.
It has to be capable of taking smart decisions when it has a lot of requests for resources, in a way that the user can use effectively and fairly the computer.

There is another view for an OS! haha
It is the control of the various I/O devices and user programs, it is a _control program_, manages the execution of user programs, _preventing improper use of the computer!_
It is specially concerned of the manage of the operation and control of I/O devices.

Making a definition of an Operating System is difficult, but one useful definition is:
An operating system is the one program running all the times on the computer.
Usually called the _kernel_, along with the kernel we have the _system programs_, which are associated with the OS but are not necessarily part of the kernel!

And _application programs_, which are programs not associated with the operating system.

##### Summary
An operating system contains the kernel, middleware frameworks that ease the application development and provide features (such as a camara app in a mobile), and system programs which are managing the hole system. 
Most of this book is concerned about the kernel.

### [[Computer System Organization]]

### [[Computer System Architecture]]

### [[Operating-System Operations]]
