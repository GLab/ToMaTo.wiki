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

            qemu-img convert -c -O qcow2 /var/lib/vz/images/$VMID/vm-$VMID-disk-1.qcow2 debian-$VERSION-glab_$XARCH.qcow2

 * $VMID=Any numeric identification
 * $VERSION=numeric version (5.0 or 6.0)
 * $XARCH=x86/x86_64               

## Ubuntu templates
1. Create VM and boot with installer
 * 10 GB HDD (must be new, use qcow2)

2. Start installation
 * Language: english, germany
 * Keymap: german, Germany - eliminate dead keys 
 * Hostname: ubuntu
 * Domain: [leer]
 * Set clock timezone to Europe/Berlin
 * Partition: Guided, full disk, single partition layout, no swap partition

3. Configure the installation
 * Username: user
 * User password: glab-user
 * Do not encrypt home directory
 * No automatic updates 
 * Select OpenSSH server in Software selection   
 * Install grub
 * Reboot

4. Update and configure the system
 * Upgrade installed pakages
 
             apt-get update
             apt-get dist-upgrade
        
 * Set value 'glab-root' as root password

             sudo passwd root       
        
5. Install additional software

        apt-get install screen ssh tcpdump iperf

6. Disable SSH service

        /etc/init.d/ssh stop
        update-rc.d -f ssh remove
        mv /etc/init/ssh.conf /etc/init/ssh.conf-disabled

7. SSH host-keys generation
 * Create a System-V style init script
 
             cat << EOF > /etc/init.d/ssh_gen_host_keys
             #! /bin/sh
             ### BEGIN INIT INFO
             # Provides:             sshd_gen_host_keys
		     # Required-Start:       $remote_fs $syslog
             # Required-Stop:        $remote_fs $syslog
             # Default-Start:        2 3 4 5
             # Default-Stop:         0 1 6        
             # Short-Description:    OpenBSD Secure Shell server
             ### END INIT INFO

              set -e

             # /etc/init.d/ssh_gen_host_keys: create new host keys for the "secure shell(tm)" daemon 

             case "\$1" in
               start)
                if [ ! -e /etc/ssh/ssh_host_rsa_key ]  || [ ! -e /etc/ssh/ssh_host_dsa_key ] || 
                   [ ! -e /etc/ssh/ssh_host_rsa_key.pub ] || 
                   [ ! -e /etc/ssh/ssh_host_dsa_key.pub ]; then
                    rm -f /etc/ssh/ssh_host_*
                    ssh-keygen -f /etc/ssh/ssh_host_rsa_key -N '' -t rsa > /dev/null 2>&1
                    ssh-keygen -f /etc/ssh/ssh_host_dsa_key -N '' -t dsa > /dev/null 2>&1
                    #ubuntu 11.x 
                    sal=`grep -q ecdsa /etc/ssh/sshd_config`;
                    [ $? -eq 0 ] && ssh-keygen -f /etc/ssh/ssh_host_ecdsa_key -N '' -t ecdsa  > /dev/null 2>&1
                fi
               ;;
               stop)
                # 
               ;;
               *)
                echo "Usage: /etc/init.d/ssh_host_rsa_key {start} "  
                exit 1;
             esac

             exit 0;

             EOF
 
 * Install ssh_gen_host_keys init script
             
             chmod a+x /etc/init.d/ssh_gen_host_keys
             update-rc.d ssh_gen_host_keys start 15 2 3 4 5 . stop 85 0 1 6 .

8. Cleanup, clear logs and history

        kill `pidof dhclient3`
        echo > /etc/resolv.conf
        apt-get --purge clean
        rm /etc/ssh/ssh_host_*
        find /var/log/ -name "*log" -type f |xargs  -I % sh -c "cat /dev/null > %" 
        [ -f /var/log/wtmp ] && cat /dev/null > /var/log/wtmp
        [ -f /var/log/wtmp ] && cat /dev/null > /var/log/messages
        [ -f /var/log/debug ] && cat /dev/null > /var/log/debug
        [ -f /root/.bash_history ] && cat /dev/null > /root/.bash_history
        history -c
        shutdown -h now

9. Create compressed image
 * On host:

            qemu-img convert -c -O qcow2 /var/lib/vz/images/$VMID/vm-$VMID-disk-1.qcow2 ubuntu-$VERSION-glab_$XARCH.qcow2
           
 * $VMID=Any numeric identification
 * $VERSION=numeric version (5.0 or 6.0)
 * $XARCH=x86/x86_64                     

## Fedora templates

The following task sequence is for the installation of a fedora netinst media.

1. Create VM and boot with installer
 * 10 GB HDD (must be new, use qcow2)

2. Start text mode installation
 * Add 'linux text' to the boot options of the first grub menu entry 
 * Language: english
 * Keymap: de
 * Set clock timezone to Europe/Berlin
 * Partition: Use entire drive, no swap partition
 * Root password: glab-root

3. Configure network installation
 * Setup IPv4 support with DHCP  
 * Reboot

4. Update and configure the system
 * Upgrade installed pakages
 
             yum -y check-update
             yum -y update
        
 * Create 'user' account and set 'glab-user' as password

             useradd user
             passwd user 
        
5. Install additional software

        yum -y  install tcpdump iperf screen 

6. Disable network services
 *  SSH daemon 
 
            /etc/init.d/sshd stop
            chkconfig --del sshd
         
 *  Other network services
           
            yum -y erase httpd* 
            yum -y erase sendmail*
            yum -y erase samba samba-common samba-client samba-swat
            yum -y erase bind 

7. Setup network
 * Setup parameters for eth0
 
            cat << EOF > /etc/sysconfig/network-scripts/ifcfg-eth0
            DEVICE=eth0
            BOOTPROTO=dhcp
            ONBOOT=yes

            EOF
          
 * Setup network service at system startup         
 
            chkconfig --level 3 network on
            
8. Cleanup, clear logs and history

        kill `pidof dhclient3`
        echo > /etc/resolv.conf
        yum clean all
        rm /etc/ssh/ssh_host_*
        find /var/log/ -name "*log" -type f |xargs  -I % sh -c "cat /dev/null > %" 
        [ -f /var/log/wtmp ] && cat /dev/null > /var/log/wtmp
        [ -f /var/log/wtmp ] && cat /dev/null > /var/log/messages
        [ -f /var/log/debug ] && cat /dev/null > /var/log/debug
        [ -f /root/.bash_history ] && cat /dev/null > /root/.bash_history
        history -c
        shutdown -h now

9. Create compressed image
 * On host:

            qemu-img convert -c -O qcow2 /var/lib/vz/images/$VMID/vm-$VMID-disk-1.qcow2 fedora-$VERSION-glab_$XARCH.qcow2
 
 * $VMID=Any numeric identification
 * $VERSION=numeric version (5.0 or 6.0)
 * $XARCH=x86/x86_64 