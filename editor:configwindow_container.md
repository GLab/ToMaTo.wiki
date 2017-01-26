# Container-Based Element Configuration Window

## Introduction
Here you can set specific parameters for your OpenVZ device.

## Values

**Name:** The on-screen name of the device. This will not affect your experiment.

**Site:** The site on which the device will be created. Note that the network connection between different sites is the Internet.

**Profile:** The [[performance profile|Devices]] for this device. This will set the device's performance.

**Template:** The [[device template|Devices]] to be used when preparing the device. This determines the device's operating system if you don't upload an own disk image after preparing. When the device is prepared, changing the template will reset your disk image to the new template, deleting all data which has been stored on it.

**Segment Separation:** Affects the editor's presentation of links, when 'colorify segments' is enabled.

**Hostname:** The device's hostname (as in /etc/hostname)

**IPv6 Gateway, IPv4 Gateway:** IP Gateway configuration for your device.

**Root Password:** The device's root password.