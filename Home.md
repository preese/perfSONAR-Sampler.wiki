This project doesn't do any network monitoring!  It does show how you can set up the files from the perfSONAR github site to set up testpoint nodes and then a central management Maddash web sites, incorporating the monitoring details from the testpoint hosts.

This is essentially a virtual machine implementation of Andy Lake's one page "MaDDash and perfSONAR Install" document (see https://...)

The project site has the Vagrant and Ansible files needed to implement the effort.  However, to get there a number of steps must be done to get the initial environment ready for the install process.

I've intentionally tested this on a very small system, a Gigabyte BRIX.  It has a 4 core Celeron CPU, 8G of RAM, and a 130g SSD drive.  The project works on this level of hardware but barely.  If you have a larger box for this demo system, it will save you waiting time during the installs.

The project uses libvirt KVM virtual machines, generally these are based on Centos or Fedora base systems.  Again I'll be using Centos 7, which works but things would go smoother using a Fedora33 OS instead (the perfSONAR/MaDDash vms will use Centos 7).  Related to using libvirt VMs, the project uses MacVTap networking.  This has a number of advantages that I won't go into.  It does require one extra bit of hardware however.  The system you'll use for the base system needs a second ethernet port!  Many systems come native with that, use that if your system has it.  The BRIX doesn't have the second port so I used an USB to Enet dongle and it worked out just fine.

A few more setup details.  You'll need to have management access to a DHCP server and a DNS server.  For networking, you could be bold and use a public network or more likely use a non-routeable private segment.  The files use the 192.168.1.0/24 net, but that can be adjusted if needed.