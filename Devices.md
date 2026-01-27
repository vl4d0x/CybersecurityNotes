	#### Device Files
It is easy to manipulate must of the devices on Unix systems because the kernel present the I/O an interface to processes in a form of file.
These device files are some times called _device nodes_.

But, not all devices are accessible with this interface.

##### permission character
Well the title is how we named it, but if we see the permission bits in a file, if we have the next characters:
- _b_ -> block
Programs access data in a _block device_ in fixed chunks. That's because disks are easy to split up in blocks of data, that's easy to index. Processes have random access to any block in the device with help of the kernel.

- _c_ -> character
_character devices_ work with data streams. Basically is an I/O device, you can write data to the device, and read data from it.
It's important to know that when you perform a data interaction between a character device, the kernel does not back up or examine data after is sent to a process or device.

- _p_ -> pipe
Called _Named pipes (FIFOS)_
Are like character devices, with another process at the other end of the I/O stream instead of a kernel driver.
Basically, at the end of the stream operation, it send you to another process.


- _s_ -> socket
_Socket_ They are special purpose interfaces frequently used for interprocess comunication.
This are not physical devices. They're interfaces which act as devices.

_Note ->_ Not all devices have a file interface like the mentioned before.
~

#### The sysfs Device Path
The /dev and file interface is a convenient way to interact with devices, but is also a very simplistic scheme.
The name of the device in the file type tells you something. but not a lot.

Another problem is, the kernel assign the name to the device in the order they're found, so a same device can have different name in different bootings.

_sysfs_ is the other interface, which offers basically a filesystem, with directories and files, now it's not just a file.

/dev is for user programs, /sys/devices is for humans getting info about a device.
~

For example, to access the disk, we have two interfaces, the block device and the sysfs device, the /dev/sda helps to give disk access to user processes.

The sysfs device interface, which is /sys/devices (and a lot more) is used to view information and manage the device.
This info is primarily used to be read by programs, not by humans.

##### Command for watching devices with udevadm
 udevadm info --query=all --name=/dev/sda

##### Common /dev utilities
- /dev/null
If you write on it, it destroys the data.
If you read it, it gives you an EOF.

- /dev/zero
It provides as null characters as you read.

- /dev/tty
Si lo leemos, nos da el input que escribamos en la consola.
Si redirigimos texto, lo escribira en la terminal.
TTY es una terminal de texto virtual.
Nuestra terminal, como konsole usa una tty.

- /dev/ptmx
Comunicate with pseudo terminal, this terminal has the behaviour of a normal terminal, but is divided in two parts:
-> Master (PTM): Communicates with the program who wants to control the terminal
-> Slave (PTS): Acts as a normal terminal (bash runs over this)
When we create a PTY, it is created a master in /dev/ptmx and /dev/pts/X

- /dev/mem


#### dd and devices
The program dd is extremely useful when working with block and character devices.
The usage is to read and write from file devices.

The sytax is different to common UNIX commands

`dd if=/dev/zero of=new_file bs=1024 count=1`

##### dd important options
- if=file -> The input file, the default is the standard input
- of=file -> The output file, the default is the standard output
- bs=size -> dd will read this amount of bytes at a time
- count=num -> The total number of blocks to copy


#### Device name summary
When searching for a specific device, you can use _udevadm info_ and search for a specific device in /dev or /sys.

If searching for a device already visible to the system, use _mount_ command.

Run cat /proc/devices to watch all the devices the system has its drivers.
Remember we have _major numbers_, which are used to identify a device

##### Hard disks
Most hard disks attached to current Linux systems are identified with a name 'sd' followed by some number.
And the system creates different files for the different partitions in the disk, such as a file sda1 and a file sda2.

The naming of sd comes from SCSI disk. _Small Computer System Interface_ and was initially a protocol for communication between devices such as disks. Although traditional SCSI hardware is no longer used, the protocol is still used in most of the modern machines, it is everywhere thanks to its adaptability.
For example, USB devices use it to communicate. And at a certain point SATA devices do.
We can use the command 'lsscsi' to watch all the devices which use SCSI protocol.

The system gives the name sd* to the disks in the order it founds them, so if you remove one disk, it might cause problems, that's why it was created the Universally Unique Identifier (UUID) for persistent disk device access.

##### Terminals: /dev/tty*, /dev/pts/* and /dev/tty
_Terminals_ are devices for moving characters between a user process and a I/O device, usually for text output on a terminal screen. 

In the early days, it was a physical device connected to the computer, now a days the term stuck, and it means any terminal.

But the real physical terminals, does not longer exist xd.

_Pseudoterminal_ devices are emulated terminals that understand the I/O features of the real terminals. But rather to talk to a real piece of hardware, the kernel presents the I/O device to a piece of software, such as the shell we use.
It has two ends:
_Master_ -> Which the programs and processes use. The emulator, konsole for example, communicates with the master side
_Slave_ -> Which acts as a tty, where the shell runs.

The kernel manages both tty and pts as devices!!!
In /dev/tty* or /dev/pts/*

TL:DR XD
/dev/tty* is the terminal, basically, processes interact with this device to interact with the prompt.
/dev/pts/* is a filesystem dedicated to manage the pseudoterminals, it creates the master side and the slave side. Master managed by /dev/ptmx the slave(s) via /dev/pts/* .
Master interacts with the virtual resources , slaves are the terminals we have opened.
We have pairs of master/slave, one slave for each master.


##### Display modes and Virtual Console
Linux has primarily two display modes:
- Text mode
- X Window System server (graphics mode, usually via a display manager).

##### Serial ports /dev/ttyS*
We cannot do very things in the command line with serial ports because there are so many settings to worry about.

##### Parallel ports /dev/lp0 and /dev/lp1
This interface has been replaced by USB. You can send a file via cat, but you will need to reset the port.

##### Audio devices: /dev/snd/* , /dev/dsp, /dev/audio, and More
Linux sound is primarily managed by user processes.

##### Creating device Files
In modern linux systems you do not create your own device files.
This is not longer done like this, but I'll show it for educational purposes:

- mknod /dev/sda1 b 8 2
Where we specify the major and minor numbers, also that is a block device.

The solution for technical difficulties and boring stuff about devices was the creation of _udev_ and _devtmpfs_

#### udev (userspace /dev)
We've seen how unnecessary complexity in the kernel is dangerous because it can easily damage the system and cause system inestability.

Device file management is one of this examples: If you can create device in the user space, why tf would you want to create them in the kernel?
Well the kernel can send notifications to a user-space process (Called _udevd_), which is a daemon.
For example, if we connect a USB flash drive, the kernel can send a notification that there is a new device attached. udevd send the notification
Then, the user-space process manages the device, examines its characteristics, creates a device file, and performs any device initialization.

Udev manages the /dev file

That was in theory, in reality, device files are necessary early in the boot procedure, so udevd must init early. To create devices, udevd cannot depend in devices that are not created by him already. 
It has to be fast, so the whole system do not have to wait until udevd start.
_devtmpfs_ was created due to this problem.

#### devtmpfs
The kernel creates device files as necessary, and it notifies udevd that a new device is available.
So, udevd does not create the device files, but it performs the device initialization and process notification.

Additionally, it creates a number of symbolic links in /dev to further identify this devices. 
We can find examples in the directory /dev/disk/by-id, where each attached disk has one or more entries.
![[Pasted image 20250604174233.png]]
It creates the symbolic links for each partition (if there are).


#### [[Daemon]]


#### udev
We can create devices in the user space, but why should we want to create a device in kernel space?
The Linux kernel can send notifications to a user-space process (called udevd)