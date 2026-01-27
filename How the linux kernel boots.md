In this section, we will learn how the kernel moves into memory up to the point the first user process starts.

A simplified process of the boot process looks like this:
1. The machine's BIOS or boot firmware loads and runs a boot loader.
2. The boot loader finds the kernel image on the disk, loads it into memory, and starts it.
3. The kernel initializes the devices and its drivers.
4.  The kernel mounts the root filesystem.

5. The kernel starts a program called _init_ with a process ID of 1. This point is the _user space start_.
6. _init_ sets the rest of the system process in motion.
7. At some point, init starts a process allowing you to log in, usually at the end or near the end of the boot.

This chapter covers up to the _4_ stage, the next stages are covered in the next chapter.

#### Startup messages
Traditional unix systems produce many diagnostic messages upon boot that tell you about the boot process.
The messages come first from the kernel, and then from processes and initialization procedures that init starts.

These messages in some cases aren't very informative.
Linux distros try to hide this messages, and modern hardware makes difficult to see what's happening (because of the speed).

We have to options:
- Look at the kernel log file -> /var/log/kern.log. Nowadays, some of this logs have been replaced with the _Joutnal_. The journal stores the same, and more, information logs. The command is -> _journalctl_.
- Use the _dmesg_ command.


The user-space startup also creates logs, but these logs are usually printed in other files, some versions of _init_ such as systemd, or upstart, can capture messages and print them into console.

#### Kernel initialization and Boot Options
Upon startup, the linux kernel initializes in this general order:
1. CPU inspection
2. Memory inspection
3. Device bus discovery
4. Device discovery
5. Auxiliary kernel subsystem setup (networking, and so on)
6. Root filesystem mount
7. User space start

In the initialization process, the kernel must mount a root file-system before starting init. In general, we won't worry of any of this.
Except that some necessary components may be loadable kernel modules rather than part of the kernel.
On some machines, you need to load the _kernel module_, before the root fs is mounted.
We'll cover this problem in later chapters. (The initial RAM filesystem chapter).

