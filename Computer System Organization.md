A modern general purpose computer consist of a CPU (or CPUs) connected to other _device controllers_  via a common _bus_ that provides access to processor and shared memory.

About device controllers, more than one device can be attached to the controller, for example, in a usb port, we can connect a usb hub, and connect various usb devices.

#### Device controller
A device controller is the responsible of handling the data between the I/O devices and its buffer memory.
The device controller maintains some local buffer storage and a set of special purpose registers.

Some times, the device controller is told to be hardware and software, but the correct thing is refer to the _hardware_.

#### Device driver
Is the _software_ manager of the device controller.
The driver understands the controller, and gives the interface between the OS and the device.

The CPU and device controllers can execute in parallel, competing for _memory cycles_.
_Memory cycles ->_  It is the operation of writing a byte in memory.

To have an organized and functional manage of various systems trying to write and read from main memory, a _memory controller_ synchronizes access to memory.


#### [[Interrupts]]

#### [[Strorage Structure]]
