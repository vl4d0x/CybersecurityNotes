There is a standard in the linux directory structure, which is called Filesystem Hierarchy Standard, or FHS.

![[Pasted image 20250419085247.png]]

- _/bin_ -> Contains ready to run programs, also called executables
- _/dev_ -> Contain device files
- _/etc_ -> This is a core system configuration directory. Contains the user password, boot, device, networking, and other setup files. Many items here are specific to the machine's hardware, for example etc/X11 contains information about the graphics card.
- _/home_ -> Holds personal directories for regular users.
- _/lib_ -> Abbreviation for library, contains code that executables can use.
- _/proc_ -> Provides system statistics. It also contains information about running processes as well as kernel parameters.
- _/sys_ -> Similar to proc, but it provides a device and hence an interface to it.
- _/sbin_ -> System executables, we can't access to this programs via a command (like ls). We need to be root to execute them and, are system specific.
- _/tmp_ -> Area for small temporary files, usually cleaned up by the OS when it boots.
- _/usr_ -> Contains large directory hierarchy. Here is where most of user-space programs and data reside. 
- _/var_ -> Were programs record runtime information.
- _/boot_ -> Contains kernel boot loader files. But this files pertain only to the very first stage of linux startup.
- _/media_ -> A base attachment point for removable media, such as a flash drive.
- _/opt_ -> Third party software.

#### Kernel location
On linux systems, the kernel is normally in /vmlinux or /boot/vmlinuz. 
A _boot loader_ loads this file into memory. This just happens when we boot up system, but when the system is running already, it does not need to do it again. But, there are some modules, called _loadable kernel modules_ which can load during the course of normal operation.
They are located under /lib/modules.

#### Sudo
Sudo stands for 'Superuser do', and it gives you temporary privileges of superuser to perform a task

#### sudoers
Of course, systems won't let any one to perform a superuser task, you must configure privileged users in your /etc/sudoers file.

Also we can configure, which users can perform superuser tasks without need of entering the password.

