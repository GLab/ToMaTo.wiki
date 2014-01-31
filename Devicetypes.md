# Device Types
Since version 2.1 ToMaTo supports three types of [[devices]]: Programmable (_Repy_) Devices, KVM and OpenVZ virtual machines.

## [[OpenVZ Device|OpenVZDevice]]
OpenVZ devices are light-weight virtual machines that translate kernel calls to kernel calls of the host kernel. OpenVZ offers complete usermode access to the virtual machines and a limited kernel-mode access. The kernel mode access allows to:

  * Manage networking hardware
  * Use raw sockets
Common problems with OpenVZ stem from these limitations:

  * Only Linux
  * No kernel modules
  * No kernel changes
  * No NFS mounting
  * No graphical hardware, and thus no desktop environent possible

## [[KVM Device|KVMDevice]]
KVM devices are heavy-weight virtual machines that emulate a whole computer with generic hardware. Most things that are possible on physical computers is also possible on KVM. Most operating systems run on KVM. Known limitations include:

  * Virtualization solutions might not work. Since the virtual machine itself is virtualized it does not expose the AMD-V/VT-x processor features to the guest operating system.
  * The hardware clock runs on GMT time zone. This will be a problem with Microsoft operating systems since they assume the hardware clock to be local time.
  * Timer precision will not be as high as on real hardware since the virtual machine's process is scheduled by the host system.

## [[Programmable Device (Repy)|ProgrammableDevice]]
Programmable devices are essentially scripts that can work with networking packages. These scripts can be written in a Python dialect called [[Repy]] and can read and write raw Ethernet packets to/from their network interfaces. Programmable devices are very light-weight as they are just small Python scripts.

## Choice of device type
On the first look KVM seems to be the better choice as it allows more operating systems and does not limit operating system functionality. OpenVZ though, is a very light-weight solution that gives quick access to linux machines and is mucch easier to handle than KVM. (E.g. OpenVZ allows users to configure that root password or the IP addresses of the interfaces.). Additionally, KVM consumes a lot of resources on the testbed, so it should be avoided if it is not necessary.

This list of criteria can help with the choice:

* Do you need realtime functionality or extremely precise timing? => Use a physical system (not supported by ToMaTo)
* Do you need to run hardware virtualization inside the device? => Use a physical system
* Do you want to test your own low-level protocol? => Use Programmable Devices
* Do you want to apply simple modifications to packets? => Use Programmable Device
* Do you need an operating system other than Linux? => Use KVM
* Do you need to access the hardware? => Use KVM
* Do you need to modify the kernel or load modules? => Use KVM
* Do you need to setup routing tables, ipables or mount filesystems => Use KVM
* Otherwise => Use OpenVZ