The components of a disk are:
- ![[Pasted image 20250701205928.png]]
We will deep in each part later in this notes.

- Partition: Is basically how is divided the whole disk.
- Filesystem: The database of files and directories that we use all the time to interact with the _user space_.

If we want to get data from a file. We need the partition where the data resides, and then search it in the filesystem of the partition for the data.

Random note -> We can interact with the disk via a Filesystem or via the disk device.

### Partitioning disk devices
The two most common _partition tables_ are: 
- Master Boot Record (MBR)
- Globally Unique Identifier Partition Table (GPT)

For creating partitions in our disk, we can use several tools. Such as fdisk, gdisk, parted or gparted.
All of them are ok.

One main difference between fdisk and parted is that in fdisk you create the design of the partition table before you write it, in parted you write them as you execute the commands hehe.

Both utilities work in user space,there is no need of kernel support. That's because in user can access to the block device

### Filesystems
The filesystem is a form of database. It turns the simple block device to a sophisticated hierarchy of files and subdirectories that users can understand.

The _Virtual File System_ abstraction layer completes the filesystem implementation, it is kind of a translator, and standarize communication between different device types and the kernel control commands.
The VFS ensures the implementation of the filesystem will work so that user-space applications access to the files and directories in the same manner.

You only have to create a filesystem once, when you are setting up a linux system by the very first time.
You must not create another fs over another fs, because it eventually destroy the data.

### Mounting a filesystem
On Unix, the process of attaching a filesystem is called _mounting_.
When the system boots, it reads some configuration data and mounts root (/) based on the configuration data.

In order to mount a fs, you must know the following information:
- The filesystem's device (almost all the times, a disk partition; where the actual file-system resides)
- The filesystem type
- The _mount point_-- that is, the place in the current system's directory where the fs will be attached. The mount point is always a normal directory. It doesn't have to necessarily be below /;

The mounting syntax command is pretty easy:
mount -t type device mountpoint

You can also use the UUID to refer to a specific fs.

Some common mounting options are:
- -r -> mounts the system in read only mode.
- -t -> specifies the fs type, such as ext4, fat32 whatever.
- -n -> Mount without reporting in /etc/mtab, this means there won't be record, and you do not need permissions to write in this file. This way you can repair stuff, or mount without superuser permissions in /etc/mtab.

If we want to use long options, we must use the -o flag, and then the arguments in the old way.
The most used long options are:
- exec, noexec -> Enables or disables execution of programs on the filesystem
- suid, nosuid -> Well, if you can add the s bit in the permissions.
- ro -> Mounts the filesystem in read only
- rw -> Mounts the fs in read-write mode
- conv=rule (Fat based file-systems) -> Converts new characters into files based on the rule (I dunno why the fuck you would use this, but the book says you should use it in read only mode).

##### Remounting a system
The most common situation where you want to remount a fs, is when it is on read only, and you want to convert it into rw (when repairing stuff).

the command is:
`mount -n -o remount /`

##### The /etc/fstab Filesystem table
Here, basically we have the information of all the fs we want to mount when booting our system. So we don't have to do it manually.