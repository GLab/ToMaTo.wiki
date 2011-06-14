# KVM Template Instructions

## Debian templates
1. Create VM and boot with installer
 * 10 GB HDD (must be new, use qcow2)

2. Start installation
 * Language: english, germany
 * Keymap: german
 * Hostname: debian
 * Domain: [leer]
 * Partition: Guided, full disk, single partition layout

3. Configure the installation
 * Root password: glab-root
 * Username: user
 * User password: glab-user
 * No package groups
 * Install grub
 * Reboot

4. Update the system

        apt-get update
        apt-get dist-upgrade

5. Install additional software

        apt-get install screen ssh tcpdump iperf

6. Disable services

        /etc/init.d/ssh stop
        update-rc.d -f ssh remove

7. Fix SSH host-keys (must be done again after each login)
 * Wont work for squeeze

             rm -f /etc/ssh/ssh_host_*
             cat << EOF > /etc/rc2.d/S15ssh_gen_host_keys
             #!/bin/bash
             ssh-keygen -f /etc/ssh/ssh_host_rsa_key -t rsa -N ''
             ssh-keygen -f /etc/ssh/ssh_host_dsa_key -t dsa -N ''
             rm -f \$0
             EOF
             chmod a+x /etc/rc2.d/S15ssh_gen_host_keys

8. Cleanup

        kill `pidof dhclient3`
        echo > /etc/resolv.conf
        apt-get --purge clean
        shutdown -h now

9. Create compressed image
 * On host:

            qemu-img convert -c -O qcow2 /var/lib/vz/images/$VMID/vm-$VMID-disk-1.qcow2 debian-5.0-glab_x86.qcow2