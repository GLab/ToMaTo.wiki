# OpenVZ Device
OpenVZ Devices use the [OpenVZ](http://wiki.openvz.org) virtualization technology.

## Features
OpenVZ offers complete usermode access to the virtual machines and a limited kernel-mode access.
The kernel mode access allows to:

 * Manage networking hardware
 * Use raw sockets

Common problems with OpenVZ stem from these limitations:

 * No kernel modules
 * No kernel changes
 * No NFS mounting
 * No graphical hardware, and thus no desktop environent possible

## Virtual Hardware
OpenVZ does not emulate hardware at all.

## Console
The console access is realized as a shell inside the virtual machine. The access is comparable to an ssh session. Multiple concurrent windows will show the same console but when all windows showing the console are closed the console will be terminated and the next window will show a new clean console.
This has several implications:

 * The console does not require any login. This does not mean that the system is insecure, the ssh server will prompt for a login as normal.
 * The console is text-based, so no graphical programs can be executed.
 * When the last window showing the console is closed the console and all programs are terminated. (Use the program "screen" to keep applications running)
 * The meaning of pressed keys depends on the keyboard layout of the real keyboard of the user.

## Images
The root file-system is stored in a folder on the host machine. The file-system can be download and uploaded as a tar archive compressed with gzip (.tgz or .tar.gz).
When extracting or creating such an image keep in mind that file ownership can only be set properly if the user has root permissions and all the users and groups in the image exist. When this is not done properly the resulting compressed archive will not be bootable.


## Templates
Additional templates can be found at [[http://wiki.openvz.org/Download/template/precreated]]

The following rules apply for all OpenVZ templates:

 * Templates must not run any external services on startup to minimize the security threat.
 * Templates must allow simple upgrades using standard methods
 * Templates must allow to set passwords using `passwd` and to configure networking using `ifconfig`, `route` or one of `dhclient3` and `dhcpcd`
 * Uninstall unneeded packages and disable unneeded services

see [[OpenVzTemplateInstructions]] for detailed instructions

## [[Executable Archives|ExecutableArchives]]
The archive directory is always available at /mnt/nlXTP, even if the guest modules are not installed.