[Home](home) > [Installation and configuration manuals](manuals) > XEN server configuration

This wiki page is meant to encapsulate the typical configuration of a XEN server to be managed by the VM AM. 

##Targeted configuration

##Requierements

* GNU/Linux physical dedicated Server
* Following packages are required (Debian-like OSs): 
  
  `apt-get install xen-linux-system-2.6-xen-amd64 vlan python-libvirt libvirt-dev` 
     
  or according to server architecture:
  
  `apt-get install xen-linux-system-2.6-xen-686 vlan python-libvirt libvirt-dev`

##Procedure

1. Install packages shown in requirements. Make the following changes 

> mv /etc/grub.d/10_linux /etc/grub.d/50_linux

> reboot

1. Edit `/etc/modules` and add:

> 8021q

> loop max_loop=64

2. Edit xend file configuration at `/etc/xen/xend-config.sxp`, and enable (uncomment) following lines:

>(xend-http-server yes)

>(xend-port 8000)

>(network-script 'network-multi-bridge-vlan')

3. Make sure all the scripts under /etc/xen/scripts/ do have execution permission:
> chmod +x /etc/xen/scripts/*


##References
* <http://wiki.xensource.com/xenwiki/XenNet>
* [network-bridge-vlan](https://github.com/downloads/fp7-ofelia/ocf/network-bridge-vlan)
* [network-multi-bridge-vlan](https://github.com/downloads/fp7-ofelia/ocf/network-multi-bridge-vlan)