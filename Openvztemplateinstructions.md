# Template creation instructions

## Debian systems
01. Bootstrap a new debian installation

        debootstrap --arch $ARCH $DIST /var/lib/vz/private/$VMID ftp://ftp.us.debian.org/debian/

 * $ARCH=i386/amd64
 * $DIST=lenny/squeeze
 * $VMID=any empty vm id


02. Setup a VM for the debian installation

        vzctl set $VMID --applyconfig pve.auto --save
        vzctl set $VMID --searchdomain $DOMAIN --ipadd $IP --hostname test.$DOMAIN --nameserver $NS1 -- nameserver $NS2 --save

 * $DOMAIN=dns search domain
 * $IP=any empty ip
 * $NS1, $NS2=nameserver IPs

03. Start and enter the VM
        vzctl start $VMID
        vzctl enter $VMID

04. Update apt sources and update the system

        cat <<EOF >/etc/apt/sources.list
        deb http://ftp.debian.org/debian $DIST main contrib
        deb http://security.debian.org $DIST/updates main contrib
        EOF
        apt-get update
        apt-get dist-upgrade

 * $DIST needs to be set again inside VM

05. Install additional packages (ssh, screen, iperf, tcpdump, ...)

        apt-get install ssh screen iperf tcpdump

06. Fix some problems

        chmod 700 /root
        sed -i -e '/getty/d' /etc/inittab
        sed -i -e 's@\([[:space:]]\)\(/var/log/\)@\1-\2@' /etc/*syslog.conf
        rm -f /etc/mtab
        ln -s /proc/mounts /etc/mtab

07. Disable all services

        update-rc.d -f ssh remove
        /etc/init.d/ssh stop

08. Fix SSH host-keys (must be done again after each login)

        rm -f /etc/ssh/ssh_host_*
        cat << EOF > /etc/rc2.d/S15ssh_gen_host_keys
        #!/bin/bash
        ssh-keygen -f /etc/ssh/ssh_host_rsa_key -t rsa -N ''
        ssh-keygen -f /etc/ssh/ssh_host_dsa_key -t dsa -N ''
        rm -f \$0
        EOF
        chmod a+x /etc/rc2.d/S15ssh_gen_host_keys

 * Wont work for squeeze

09. Setup timezone and locale

        dpkg-reconfigure tzdata
        apt-get install locales
        dpkg-reconfigure locales

10. Cleanup (must be done again after each login)

        apt-get --purge clean
        echo > /etc/resolv.conf
        rm -f /etc/hostname
        exit
        vzctl set $VMID --ipdel all --save
        vzctl stop $VMID

11. Create template

        pushd /var/lib/vz/private/$VMID
        tar --numeric-owner -zcf /var/lib/tomato/template/openvz/debian_$VERSION_glab_$XARCH.tar.gz .
        popd

 * $VERSION=numeric version (5.0 or 6.0)
 * $XARCH=x86/x86_64

12. Delete VM

        vzctl destroy $VMID

## Ubuntu
Somehow ubuntu templates do not work.