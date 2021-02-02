This project doesn't do any network monitoring!  It does show how you can set up the files from the perfSONAR github site to set up testpoint nodes and then a central management Maddash web sites, incorporating the monitoring details from the testpoint hosts.

This is essentially a virtual machine implementation of Andy Lake's one page "MaDDash and perfSONAR Install" document (see https://...)

The project site has the Vagrant and Ansible files needed to implement the effort.  However, to get there a number of steps must be done to get the initial environment ready for the install process.

I've intentionally tested this on a very small system, a Gigabyte BRIX.  It has a 4 core Celeron CPU, 8G of RAM, and a 130g SSD drive.  The project works on this level of hardware but barely.  If you have a larger box for this demo system, it will save you waiting time during the installs.

The project uses libvirt KVM virtual machines, generally these are based on Centos or Fedora base systems.  Again I'll be using Centos 7, which works but things would go smoother using a Fedora33 OS instead (the perfSONAR/MaDDash vms will use Centos 7).  Related to using libvirt VMs, the project uses MacVTap networking.  This has a number of advantages that I won't go into.  It does require one extra bit of hardware however.  The system you'll use for the base system needs a second ethernet port!  Many systems come native with that, use that if your system has it.  The BRIX doesn't have the second port so I used an USB3 to Enet dongle and it worked out just fine.

A few more setup details.  You'll need to have management access to a DHCP server and a DNS server.  For networking, you could be bold and use a public network or more likely use a non-routeable private segment.  The files use the 192.168.1.0/24 net, but that can be adjusted if needed.

Next let's plan the name,  IP, MAC addr, and domain name needed for the project.

vm1   192.168.1.210   52:54:00:73:6f:41   vm1.ufixu.com
vm2   192.168.1.211   52:54:00:73:6f:42   vm2.ufixu.com
vm3   192.168.1.212   52:54:00:73:6f:43   vm3.ufixu.com
md    192.168.1.213   52:54:00:73:6f:44   md.ufixu.com

dj1   192.168.1.214   52:54:00:73:6f:45   dj1.ufixu.com
dj2   192.168.1.215   52:54:00:73:6f:46   dj1.ufixu.com
dj3   192.168.1.216   52:54:00:73:6f:47   dj1.ufixu.com

Just to set the context, VMs create their own MAC addresses, thus the set suggested will be fine as we'll seed them.  From the MAC address, the DCHP server should provide a fixed IP number, lastly depending on how fancy your setup is, you may be able to assign a private or public FQDN to each planned VM.

Build the base system.  Use Centos7 and do a minimal install to keep the footprint small.  Once that is done you'll need to load up git, vagrant and ansible.  Git and ansible are straight forward yum installs.  Vagrant has a yum component but the libvirt provisioner needs to be added and is often tricky on Centos7 (thus the Fed33 suggestion)

sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
sudo yum -y install libvirt-daemon-kvm libvirt-client vagrant gcc-c++ make libstdc++-devel libvirt-devel
sudo systemctl enable --now libvirtd
vagrant plugin install vagrant

sudo usermod -a -G libvirt $( id -un )

https://www.onyxpoint.com/blog/vagrant-libvirt-on-centos-7/


This project doesn't do any network monitoring!  It does show how you can set up the files from the perfSONAR github site to set up testpoint nodes and then a central management Maddash web sites, incorporating the monitoring details from the testpoint hosts.

This is essentially a virtual machine implementation of Andy Lake's one page "MaDDash and perfSONAR Install" document (see https://docs.google.com/document/d/1k7FT66MKPy3JjpD5k0OFAFlTpSdFmZ6huhTUDQ2rGGY/edit?usp=sharing)

The project site has the Vagrant and Ansible files needed to implement the effort.  However, to get there a number of steps must be done to get the initial environment ready for the install process.

I've intentionally tested this on a very small system, a Gigabyte BRIX.  It has a 4 core Celeron CPU, 8G of RAM, and a 130g SSD drive.  The project works on this level of hardware but barely.  If you have a larger box for this demo system, it will save you waiting time during the installs.

The project uses libvirt KVM virtual machines, generally these are based on Centos or Fedora base systems.  Again I'll be using Centos 7, which works but things would go smoother using a Fedora33 OS instead (the perfSONAR/MaDDash vms will use Centos 7).  Related to using libvirt VMs, the project uses MacVTap networking.  This has a number of advantages that I won't go into.  It does require one extra bit of hardware however.  The system you'll use for the base system needs a second ethernet port!  Many systems come native with that, use that if your system has it.  The BRIX doesn't have the second port so I used an USB3 to Enet dongle and it worked out just fine.

A few more setup details.  You'll need to have management access to a DHCP server and a DNS server.  For networking, you could be bold and use a public network or more likely use a non-routable private segment.  The files use the 192.168.1.0/24 net, but that can be adjusted if needed.

Next let's plan the name,  IP, MAC addr, and domain name needed for the project.

vm1   192.168.1.210   52:54:00:73:6f:41   vm1.ufixu.com
vm2   192.168.1.211   52:54:00:73:6f:42   vm2.ufixu.com
vm3   192.168.1.212   52:54:00:73:6f:43   vm3.ufixu.com
md    192.168.1.213   52:54:00:73:6f:44   md.ufixu.com

dj1   192.168.1.214   52:54:00:73:6f:45   dj1.ufixu.com
dj2   192.168.1.215   52:54:00:73:6f:46   dj1.ufixu.com
dj3   192.168.1.216   52:54:00:73:6f:47   dj1.ufixu.com

Just to set the context, VMs create their own MAC addresses, thus the set suggested will be fine as we will seed them.  From the MAC address, the DCHP server should provide a fixed IP number, lastly depending on how fancy your setup is, you may be able to assign a private or public FQDN to each planned VM.

Build the base system.  Use Centos7 and do a minimal install to keep the footprint small.  Once that is done you'll need to load up git, vagrant and ansible.  Git and ansible are straight forward yum installs.  Vagrant has a yum component but the libvirt provisioner needs to be added and is often tricky on Centos7 (thus the Fed33 suggestion).

ssh-keygen -o -a 256 -t ed25519

sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
sudo yum -y install libvirt-daemon-kvm libvirt-client vagrant gcc-c++ make libstdc++-devel libvirt-devel
sudo systemctl enable --now libvirtd
sudo usermod -a -G libvirt $( id -un )
vagrant plugin install vagrant-libvirt
(https://www.onyxpoint.com/blog/vagrant-libvirt-on-centos-7/)


# config file for ansible -- https://ansible.com/
[defaults]
host_key_checking = False
