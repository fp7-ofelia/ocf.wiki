> [Home](home) > [Installation and configuration manuals](manuals) > XEN server configuration

---

This wiki page contains a step-by-setup configuration for a typical XEN server networking setup using multiple linux bridges with VLAN transparent tagging support. This configuration is roughly the one used within OFELIA for the VM service.

##Targeted configuration

![XEN server bridges configuration](http://fp7-ofelia.github.com/ocf/images/wiki/bridges.png)

Example will setup a bridge (eth1.999 in the example) to transparently tag/untag (VLAN 999 in the example), and the rest of the bridges (eth2..ethN in the example) to forward unmodified traffic. VMs in the server, with the appropriate .conf file, can have one interface in each of the bridges. 

##Requirements

* GNU/Linux physical dedicated Server
* Following packages are required (Debian-based distros): 
  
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


You should see the bridges defined in `/etc/xen/scripts/network-multi-bridge-vlan`.

### Something went wrong?
When `tmpbridge` or pan0 appear, revise the procedure specially concerning permissions in the scripts
* `/etc/xen/scripts/network-multi-bridge-vlan` configuration
* `/etc/network/interfaces` configuration.

### A sample configuration might shed some light on

But nevertheless note that this is just a configuration suited for some testing needs and may not reflect what you need.

##### /etc/xen/scripts/network-multi-bridge-vlan

Leave this at it is if you don't need to add an specific interface as a bridge other than eth1..3

##### /etc/network/interfaces
```
    auto lo
    iface lo inet loopback

    auto eth0

    auto eth1
    iface eth1 inet static
        address 192.168.1.160
        broadcast 192.168.1.255
        netmask 255.255.255.0

    auto eth1.999
    iface eth1.999 inet manual

    auto eth1.1000
    iface eth1.1000 inet static
        address 192.168.1.180
        netmask 255.255.255.0
        vlan_raw_device eth1

    auto eth2
```

##### ~$ ifconfig -a
After the reboot you may type this command to check how many interfaces are up and its data.

Note the `peth*` interfaces added by XEN.

```
eth0      Link encap:Ethernet  HWaddr 08:00:27:f6:7d:0e  
          inet6 addr: fe80::a00:27ff:fef6:7d0e/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:10369 errors:0 dropped:0 overruns:0 frame:0
          TX packets:689 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:1277854 (1.2 MB)  TX bytes:137424 (137.4 KB)

eth1      Link encap:Ethernet  HWaddr 08:00:27:81:81:b8  
          inet addr:192.168.1.160  Bcast:192.168.1.255  Mask:255.255.255.0
          inet6 addr: fe80::a00:27ff:fe81:81b8/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:4667 errors:0 dropped:0 overruns:0 frame:0
          TX packets:333 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:680901 (680.9 KB)  TX bytes:55933 (55.9 KB)

eth2      Link encap:Ethernet  HWaddr 92:40:0b:20:19:b7  
          inet6 addr: fe80::9040:bff:fe20:19b7/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:64 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:0 (0.0 B)  TX bytes:8848 (8.8 KB)

eth1.999  Link encap:Ethernet  HWaddr 7e:2f:db:86:2d:e4  
          inet6 addr: fe80::7c2f:dbff:fe86:2de4/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:64 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:0 (0.0 B)  TX bytes:8364 (8.3 KB)

eth1.1000 Link encap:Ethernet  HWaddr 08:00:27:81:81:b8  
          inet addr:192.168.1.180  Bcast:0.0.0.0  Mask:255.255.255.0
          inet6 addr: fe80::a00:27ff:fe81:81b8/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:59 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:0 (0.0 B)  TX bytes:11535 (11.5 KB)

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:16436  Metric:1
          RX packets:27 errors:0 dropped:0 overruns:0 frame:0
          TX packets:27 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:2020 (2.0 KB)  TX bytes:2020 (2.0 KB)

peth2     Link encap:Ethernet  HWaddr 08:00:27:74:95:88  
          BROADCAST MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:27 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:0 (0.0 B)  TX bytes:6198 (6.1 KB)

peth1.999 Link encap:Ethernet  HWaddr 08:00:27:81:81:b8  
          inet6 addr: fe80::a00:27ff:fe81:81b8/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:33 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:0 (0.0 B)  TX bytes:6264 (6.2 KB)
```

##References
* [1] <http://wiki.xensource.com/xenwiki/XenNet>
* [2] [network-bridge-vlan](https://github.com/downloads/fp7-ofelia/ocf/network-bridge-vlan)
* [3] [network-multi-bridge-vlan](https://github.com/downloads/fp7-ofelia/ocf/network-multi-bridge-vlan)