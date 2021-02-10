This project doesn't do any network monitoring! It does show how you can set up the files from the perfSONAR RPMS to set up testpoint nodes and then a central management Maddash web sites, incorporating the monitoring details from the testpoint hosts.



This is essentially a virtual machine implementation of Andy Lake's one page "MaDDash and perfSONAR Install" document (see https://docs.google.com/document/d/1k7FT66MKPy3JjpD5k0OFAFlTpSdFmZ6huhTUDQ2rGGY/edit?usp=sharing)


I've intentionally tested this on a small system, a Intel Nuc (NUC8i3BEK). It has a dual core Intel Core i3-8109U, 8G of RAM, and a 230g M.2 SATA drive. The project works on this level of hardware, barely. If you have a larger box for this demo system, it will save you waiting time during the installs.


The project uses libvirt KVM virtual machines, generally these are based on Centos or Fedora base systems. I'll be using Centos 7, (the perfSONAR/MaDDash vm's will use Centos 7). Related to using libvirt VMs, the project uses Macvtap networking. This has a number of advantages that I won't go into. It does require one extra bit of hardware however. The base system needs a second ethernet port! Many systems come native with that, use that if your system has it. The Nuc doesn't have the second port so I used an 'USB3 to Enet' dongle and it worked out just fine.


A few more setup details. You'll need to have management access to a DHCP server and a DNS server. For networking, you could be bold and use a public network or more likely use a non-routable private segment. The files use the 192.168.1.0/24 net, but that can be adjusted if needed.


Next let's plan the name, IP, MAC addr, and domain name needed for the project.

|Name |IP# |Mac Addr |FQDN |
| ---| ---| ---| ---|
|vm1|192.168.1.210|52:54:00:73:6f:41|vm1.ufixu.com|
|vm2|192.168.1.211|52:54:00:73:6f:42|vm2.ufixu.com|
|vm3|192.168.1.212|52:54:00:73:6f:43|vm3.ufixu.com|
|md|192.168.1.213|52:54:00:73:6f:44|md.ufixu.com|
|  |  |  |  |
|dj1|92.168.1.214|52:54:00:73:6f:45|dj1.ufixu.com|
|dj2|192.168.1.215|52:54:00:73:6f:46|dj2.ufixu.com|
|dj3|92.168.1.216|52:54:00:73:6f:47|dj3.ufixu.com|

Just to set the context, VMs create their own MAC addresses, thus the set suggested will be fine as we will seed them to the vm's. From the MAC address, the DCHP server should provide the fixed IP number, lastly depending on how fancy your setup is, you may be able to assign a private or public FQDN to each planned VM.


Build the base system with its own hard coded MAC and IP, *with the user 'vagrant' and any pword you'll remember*. Use Centos7 and do a minimal install to keep the footprint small. Once that is done you'll need to load up Git, Ansible and Vagrant. Git and Ansible are straight forward yum installs. Vagrant has a yum component but the libvirt provisioner needs to be added and is often tricky.

Vagrant install on Centos 7:

sudo yum install -y yum-utils sudo yum-config-manager --add-rep


https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo 


sudo yum -y install libvirt-daemon-kvm libvirt-client vagrant gcc-c++ make libstdc++-devel libvirt-devel 


sudo systemctl enable --now libvirtd 


sudo gpasswd -a ${USER} libvirt newgrp libvirt

See this URL for more info: https://www.onyxpoint.com/blog/vagrant-libvirt-on-centos-7/


Make a SSH key for the Vagrant user:


ssh-keygen -o -a 256 -t ed25519





Sequence: 0. Configure basic box

    a. load Centos 7 minimal, with the user 'vagrant' any pword you'll remember
    b. make a ssh key for the vagrant user
    c. load git and ansible.  Follow steps to add vagrant.
1. Vagrant up all 7 systems. (Vagrantfile plus two .json files are copied to the /vagrant directory on all systems, really only needed on md) 2. ansible ps and dj basic rpms (ps-proj.yml) 3. ansible md for rpms and start services (md-maddash.yml) 4. ansible ps to load .json file (ps-task.yml)

5. ansible md to add in disjoint lines (md-dj.yml) 6. andible dj to load .json file (ps-dj.yml)
maddash.yml maddash-dj.yml

node.yml mesh.yml dj.yml


