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

## Ubuntu systems
01. Ubuntu templates are customized for ToMaTo based on OpenVZ pre-created templates 

 * Create a VM container 

			vzctl $VMID create --ostemplate $TEMPLATE --hostname ubuntu 
       		vzctl set $VMID --applyconfig pve.auto --save
       		vzctl set $VMID --diskspace 5242880:5767168 --diskinodes 1000000:1100000 --save
       		vzctl set --onboot no

 * $TEMPLATE=a pre-created template (ubuntu-10.10-standard_0_amd64.tar.gz)
 * $VMID=any empty vm id


02. Setup the VM for network accessibility

        vzctl set $VMID --searchdomain $DOMAIN --ipadd $IP --hostname test.$DOMAIN --nameserver $NS1 -- nameserver $NS2 --save

 * $DOMAIN=dns search domain
 * $IP=any empty ip
 * $NS1, $NS2=nameserver IPs

03. Start and enter the VM

        vzctl start $VMID
        vzctl enter $VMID

04. Software packages 
 * Remove unnecessary packages

			apt-get -y purge apache*
    		apt-get -y purge sendmail-base sendmail-bin sendmail-cf sendmail-doc
    		apt-get -y purge bind9*
    		apt-get -y purge odbc*
    		apt-get -y purge gnupg
    		apt-get -y purge ldap*
    		apt-get -y purge font*
    		apt-get -y purge python2.*
    		apt-get -y purge fetchmail
    		apt-get -y purge lynx*
    		apt-get -y purge vim-runtime vim-common
    		apt-get -y purge m4 procmail
    
    		apt-get -y purge db4.8-util
    		apt-get -y purge ttf-dejavu*
 
 * Upgrade remaining packages
    
    		apt-get -y update
    		apt-get -y dist-upgrade

 * Install additional packages (ssh, screen, iperf, tcpdump, ...)

        	apt-get -y install ssh screen iperf tcpdump

05. Customize the installation 
 * Disable syslog sync 

			sed -i -e 's@\([[:space:]]\)\(/var/log/\)@\1-\2@' /etc/*syslog.conf'
		
 * Set locale to LANG=en_US.UTF-8 en_US.UTF-8 UTF-8"
 
			apt-get -y install language-pack-en-base
			echo -e  "LANGUAGE=\"en_US.UTF-8\"\nLANG=\"en_US.UTF-8\"\nLC_ALL=\"en_US.UTF-8\"" > /etc/default/locale
			dpkg-reconfigure locales

 * Set timezone
 
 			cp  /usr/share/zoneinfo/Europe/Berlin /etc/localtime
		
 * Disable all services

        	update-rc.d -f ssh remove
        	/etc/init.d/ssh stop
        	mv /etc/init/ssh.conf /etc/init/ssh.conf-disabled

06. SSH host-keys generation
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
		
07. Cleanup, clear logs and history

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
        /sbin/shutdown -h now

08. Create template

        pushd /var/lib/vz/private/$VMID
        tar --numeric-owner -zcf /var/lib/tomato/template/openvz/ubuntu_$VERSION_glab_$XARCH.tar.gz .
        popd

 * $VERSION=numeric version (5.0 or 6.0)
 * $XARCH=x86/x86_64

09. Delete VM

        vzctl destroy $VMID


## Fedora systems
01. Ubuntu templates are customized for ToMaTo based on OpenVZ pre-created templates 

 * Create a VM container 

			vzctl $VMID create --ostemplate $TEMPLATE --hostname fedora 
       		vzctl set $VMID --applyconfig pve.auto --save
       		vzctl set $VMID --diskspace 5242880:5767168 --diskinodes 1000000:1100000 --save
       		vzctl set --onboot no --save

 * $TEMPLATE=a pre-created template (fedora-14-standard_14_amd64.tar.gz)
 * $VMID=any empty vm id


02. Setup the VM for network accessibility

        vzctl set $VMID --searchdomain $DOMAIN --ipadd $IP --hostname test.$DOMAIN --nameserver $NS1 -- nameserver $NS2 --save

 * $DOMAIN=dns search domain
 * $IP=any empty ip
 * $NS1, $NS2=nameserver IPs

03. Start and enter the VM

        vzctl start $VMID
        vzctl enter $VMID

04. Software packages 
 * Remove unnecessary packages

			yum -y erase aspell
      		yum -y erase bind
      		yum -y erase fetchmail
      		yum -y erase httpd* 
      		yum -y erase sendmail*
      		yum -y erase m4 mailcap lynx procmail
      		yum -y erase samba samba-common samba-client samba-swat 
      		yum -y erase apr* cups*
      		yum -y erase vim-enhanced vim-common
      		yum -y erase diffutils  
      		yum -y erase perl 

 
 * Upgrade remaining packages
    
    		yum -y check-update
			yum -y update


 * Install additional packages (ssh, screen, iperf, tcpdump, ...)

        	yum -y  install tcpdump iperf screen 

05. Customize the installation 
 * Disable syslog sync 

			sed -i -e 's@\([[:space:]]\)\(/var/log/\)@\1-\2@' /etc/*syslog.conf'
		
 * Set locale to LANG=en_US.UTF-8 en_US.UTF-8 UTF-8"
 
			echo -e  "LANGUAGE=\"en_US.UTF-8\"\nLANG=\"en_US.UTF-8\"\nLC_ALL=\"en_US.UTF-8\"" > /etc/sysconfig/i18n

 * Set timezone
 
 			cp  /usr/share/zoneinfo/Europe/Berlin /etc/localtime
		
 * Disable all services

        	chkconfig --del sshd
        	service  sshd stop 
		
07. Cleanup, clear logs and history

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
        /sbin/shutdown -h now

08. Create template

        pushd /var/lib/vz/private/$VMID
        tar --numeric-owner -zcf /var/lib/tomato/template/openvz/fedora_$VERSION_glab_$XARCH.tar.gz .
        popd

 * $VERSION=numeric version (5.0 or 6.0)
 * $XARCH=x86/x86_64

09. Delete VM

        vzctl destroy $VMID
