# Host setup 
ToMaTo relies on the functionality provided by [Proxmox VE](http://pve.proxmox.com). All the installation steps must be executed as root.

1. Install the ToMaTo repository by adding the following line to `/etc/apt/sources.list`

        deb http://fileserver.german-lab.de/files/debian/ lenny main

2. Update the repository data with

        apt-get update

    There might be a warning about a missing public key. This can be ignored as it will be fixed in the next step.

3. Install the repository key with

        apt-get install --allow-unauthenticated -y glab-debian-archive-keyring

4. Install the ToMaTo software with

        apt-get install tomato-host

5. Reboot the host to boot the new ToMaTo kernel

6. Add the host to the ToMaTo backend

 * Note: Cluster nodes can only be added if the cluster master is also part of the ToMaTo network (master can be disabled, so no devices will be created on it)
 * Navigate to the "add host" page of the webfrontend
 * Follow the instructions on the page to add the public key of the backend
 * Add the host to the ToMaTo network (requires admin access)

## Proxmox Versions
Because ToMaTo uses a kernel module, it has to be adapted to new kernels and to Proxmox versions. ToMaTo supports the following major versions of Proxmox:

  * 1.5: This version is fully supported and the default kernel has a timer granularity of 1 ms.
  * 1.6: This version is fully supported. Please use the newer kernel version (2.6.32). This kernel has only a timer granularity of 10 ms.
  * 1.7: This version is fully supported and the default kernel has a timer granularity of 1 ms. (Please update to this version)