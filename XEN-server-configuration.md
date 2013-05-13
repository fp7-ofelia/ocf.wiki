> [Home](home) > [Installation and configuration manuals](manuals) > XEN server configuration

---

This wiki page contains a step-by-setup configuration for a typical XEN server networking setup using multiple linux bridges with VLAN transparent tagging support. This configuration is roughly the one used within OFELIA for the VM service.

##Targeted configuration

![XEN server bridges configuration](http://fp7-ofelia.github.com/ocf/images/wiki/bridges.png)

Example will setup a bridge (eth1.999 in the example) to transparently tag/untag (VLAN 999 in the example), and the rest of the bridges (eth2..ethN in the example) to forward unmodified traffic. VMs in the server, with the appropriate .conf file, can have one interface in each of the bridges. 

##Requirements

* GNU/Linux physical dedicated Server
* Following packages are required (Debian-like OSs): 
  
  `apt-get install xen-linux-system-2.6-xen-amd64 vlan python-libvirt libvirt-dev` 
     
  or according to server architecture:
  
  `apt-get install xen-linux-system-2.6-xen-686 vlan python-libvirt libvirt-dev`

##Procedure

1. Install packages shown in requirements. Make the following changes 

    ```
    mv /etc/grub.d/10_linux /etc/grub.d/50_linux
    update-grub2
    reboot
    ```

1. Edit `/etc/modules` and add:

    ```
    8021q
    loop max_loop=64
    ```

1. Edit xend file configuration at `/etc/xen/xend-config.sxp`, and enable (uncomment) following lines:

    ```
    (xend-http-server yes)
    (xend-port 8000)
    #...
    (network-script 'network-multi-bridge-vlan')
    ```

1. Make sure all the scripts under /etc/xen/scripts/ do have execution permission:

    ```
    chmod +x /etc/xen/scripts/*
    ```

1. Copy `network-bridge-vlan` and `network-multi-bridge-vlan` [2][3] to `/etc/xen/scripts`.

1. Grant execution permissions to all scripts under `/etc/xen/scripts`

    ```
    chmod +x /etc/xen/scripts/*
    ```

1. Edit `/etc/xen/scripts/network-multi-bridge-vlan` for your particular setup details.
  * Specify your control (called management in the script) interfaces (eth1.999 in the example).
  * Add your data or experimental interfaces (eth2..ethN in the example).

1. If some of those dom0 interfaces should have an IP, simply edit `/etc/network/interfaces` normally (note that renaming on interfaces according to [1], e.g. eth1->peth1, is applied **after** `/etc/network/interfaces` configuration is set).

1. [optional] You **can** disable VM state saving/restore at boot time if you desire, by editing file: `/etc/defaults/domains`, and disable `XENDOMAINS_SAVE`, and put false value to `XENDOMAINS_RESTORE`

    ```
    XENDOMAINS_SAVE=””
    XENDOMAINS_RESTORE=false
    ```

1. Reboot

    ```
    reboot
    ```

##Verification

As root, issue `brctl show` command:

```
bridge name    bridge id          STP enabled  interfaces
eth1.999       8000.00269005db67  no           peth1.999
eth2           8000.00269005dbe7  no           peth2
eth3           8000.00269005dbb7  no           peth3
```


You should see the bridges defined in `/etc/xen/scripts/network-multi-bridge-vlan`. If something went wrong, and `tmpbridge` or pan0 is appearing, revise the procedure specially concerning permissions in the scripts, `/etc/xen/scripts/network-multi-bridge-vlan` configuration and `/etc/network/interfaces` configuration.

##References
* [1] <http://wiki.xensource.com/xenwiki/XenNet>
* [2] [network-bridge-vlan](https://github.com/downloads/fp7-ofelia/ocf/network-bridge-vlan)
* [3] [network-multi-bridge-vlan](https://github.com/downloads/fp7-ofelia/ocf/network-multi-bridge-vlan)