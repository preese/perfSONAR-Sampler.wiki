# Starting the perfSONAR v5 Sampler

This project doesn't do any network monitoring! It does show how you can set up the perfSONAR tools to install Testpoint nodes and then a Maddash web site, incorporating the monitoring results from the Testpoint nodes.

This is essentially a virtual machine implementation of Andy Lake's MaDDash Quick Install Guide v4 document.

The project has been intentionally tested on a small system, an Intel Nuc (NUC8i3BEK). It has a dual core Intel Core i3-8109U, 8G of RAM, and a 230g M.2 SATA drive. The project works on this level of hardware.

The project uses VirtualBox VMs and Centos 7 (though other RPM based OS's may work, but use an OS approved for PerfSonar systems).  To make networking work smoothly, the project  does require one extra bit of hardware. The base system needs a second ethernet port.  Many systems come native with that, use that if your system has it. The Nuc doesn't have the second port so a 'USB3 to Ethernet' dongle was used instead and it worked fine.

Build the base system with a 'vagrant' user (sudo enabled) and any pword you'll remember.  Do a minimal install and add the EPEL repository and a final 'update'.

The base host needs two ethernet interfaces, but only the first one should to be active during the install. The easiest way to get this setup is to only plug in one ethernet cable to the base system during the initial install. Once Centos is installed, plug in the second ethernet cable into the second port or plug in the USB-enet adapter with the ethernet cable connected. Then use the following commands:
```
ip a

   (use this to identify the second interface, on the Nuc, with my USB-enet dongle, it is
   enp0s20f0u2.  If the network has DHCP enabled, this may be assigned an IP
   address when the cable is plugged in)
   
sudo nmcli dev disconnect enp0s20f0u2
   (this disconnects the port but leaves it in an 'up' state)
   
ip a
   (confirm the second interface is listed, and up, but doesn't have an IP addresses)
```

Once that is done you'll need to load Ansible, Vagrant and VirtualBox. Ansible and Vagrant install with basic yum commands.  VirtualBox install is a bite more involved but there are many sites with detailed directions.

Make a SSH key for the Vagrant user:

ssh-keygen -o -a 256 -t ed25519

The project can be made easier to deploy if there is a managed DHCP and DNS server available. For this 'sampler', it assumes you don't have these available. You will need to have 7 IPs available on the same network segment. Review the chart below and create a similar chart for your deployment.

Here is the chart for my systems. You'll need to make one of these using your available IPs. VM MAC addresses are ephemeral in nature, so using the ones suggested would be easiest, though not required.

## Chart for perfSONAR-Sampler
**Second host interface name:** enp0s20f0u2

Address segment for the IPs in use: 192.168.1.0/24

|Name |IP# |Mac Addr |
| ---| ---| ---|
|ps1|192.168.1.211|52:54:00:73:6f:41|
|ps2|192.168.1.212|52:54:00:73:6f:42|
|ps3|192.168.1.213|52:54:00:73:6f:43|
|md|192.168.1.2134|52:54:00:73:6f:44|

If you make changes to the above chart, plan to make similar edits to:

Top section of **Vagrantfile** and top section of **mesh.json**.

Then the IP for the MaDDash server is used in several files.

Now the base system is done and with an updated chart in hand, return to the project
[README.md-Building the VMs](https://github.com/preese/perfSONAR-Sampler/blob/main/README.md#building-and-configure-the-vms) page for more 