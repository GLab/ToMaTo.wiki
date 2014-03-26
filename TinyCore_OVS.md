1. Download CorePlus.iso

        $> wget http://distro.ibiblio.org/tinycorelinux/5.x/x86/release/CorePlus-current.iso

2. Create an empty qcow2 drive

        $> qemu-img create -f qcow2 tinycore.qcow2 10G
  
3. Boot TinyCore

        $> kvm -hda tinycore.qcow2 -cdrom CorePlus-current.iso -boot d -m 200
  * Select default boot mode

4. Install TinyCore
  * Select installer from bottom menu
  * 1st screen: "Frugal", "Whole disk", "sda"
  * 2nd screen: "ext4"
  * 3rd screen: "kmap=qwertz/de-latin1-nodeadkeys superuser"
  * 4th screen: "Core only", "Non-US keyboard layout support"
  * Shutdown TinyCore after installation
  
5. Boot installed system

        $> kvm -hda tinycore.qcow2 -m 1000
  
6. Prepare build environment

        KVM:$> cd /root; sudo su tc
        KVM:$> tce-load -wi compiletc perl5 autoconf automake openssl-1.0.0-dev linux-kernel-sources-env
        KVM:$> linux-kernel-sources-env.sh

7. Build OpenVSwitch

        KVM:$> cd /root; sudo su tc
        KVM:$> wget http://openvswitch.org/releases/openvswitch-1.9.3.tar.gz
        KVM:$> tar -xzvf openvswitch-1.9.3.tar.gz
        KVM:$> cd openvswitch-1.9.3
        KVM:$> ./boot.sh
        KVM:$> ./configure --with-linux=/lib/modules/`uname -r`/build
        KVM:$> make
        KVM:$> mkdir /root/openvswitch
        KVM:$> make DESTDIR=/root/openvswitch PREFIX=/ install
        KVM:$> sudo make modules_install
        KVM:$> cd /root/openvswitch
        KVM:$> mkdir -p lib/modules/`uname -r`/extra/
        KVM:$> cp -a /lib/modules/`uname -r`/extra/*.ko lib/modules/`uname -r`/extra/
  
8. Pack OpenVSwitch extension

        KVM:$> cd /root; sudo su tc
        KVM:$> tce-load -wi squashfs-tools-4.x
        KVM:$> wget http://tcztools.googlecode.com/hg/tcztools.tcz
        KVM:$> tce-load -i tcztools
        KVM:$> echo /mnt/sda1/tce > /opt/.tce_dir
        KVM:$> cat > openvswitch.tcz.info <<EOF
        Title:          openvswitch.tcz
        Description:    openvswitch
        Version:        1.9.3
        Author:         Many
        Original-site:  http://www.openvswitch.org
        Copying-policy: Apache 2.0
        Size:           ----
        Extension_by:   [NAME]
        Comments:       Built for TC 5.2
        Change-log:     [leave]
        Current:        [leave]
        EOF
        KVM:$> cd /root; sudo su
        KVM:$> tcz-pack openvswitch
        KVM:$> cd /root; sudo su tc
        KVM:$> tce-load -wi dropbear
        KVM:$> scp openvswitch.tcz* /mnt/sda1/tce/optional/openvswitch.tcz* USER@HOST:PATH

10. Create a new qcow2 image

        $> qemu-img create -f qcow2 openvswitch.qcow2 100M

11. Boot TinyCore

        $> kvm -hda openvswitch.qcow2 -cdrom CorePlus-current.iso -boot d -m 200
  * Select default boot mode

12. Install TinyCore
  * Select installer from bottom menu
  * 1st screen: "Frugal", "Whole disk", "sda"
  * 2nd screen: "ext4"
  * 3rd screen: "kmap=qwertz/de-latin1-nodeadkeys superuser"
  * 4th screen: "Core only", "Non-US keyboard layout support"
  * Shutdown TinyCore after installation

13. Boot installed system

        $> kvm -hda openvswitch.qcow2 -m 100
  
14. Install some usefull packets

        KVM:$> cd /root; sudo su tc
        KVM:$> tce-load -wi nano dropear openssl-1.0.0 net-tools
