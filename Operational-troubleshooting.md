[Home](home) > Operation troubleshooting

Frequent operational problems and errors.

## All Components
### Extremely slow performance on framework components.
Problem usually is that the MySQL engine is trying to make a reverse lookup for each and every external connection (especially for external MySQL servers), when for some reason DNSs are down or not able to do the reverse lookups.

To solve this issue, first check for appropiate DNSes under `/etc/resolv.conf`; primary and secondary.

In addition, MySQL engine _can_ be configured to avoid reverse lookups (it can increase a little bit performance on external MySQL queries). Adding the following at the end of `/etc/mysql/my.cfg`:
 
    #Skip name resolv
    skip-name-resolve

Remember that this change will only take effect after MySQL engine restarts

## Expedient
Nothing here yet...

## Optin Manager
### Requests from the Web UI do not appear as `Requests`. Were are they?
No, they don't. Requests made through the Expedient plugin can be found in the menu `Administrate Flowspace`->`Add rule` of the Optin Manager Web UI.

## VM AM
### VMs appear in the VM AM GUI and are being created, but state in the Fronted is not updated

The communication between VM AM and Expedient (and also between VM AM and agent) is fully asynchronous. Make sure there are no firewall rules between these three components and that `VTAM_IP`, `VTAM_PORT` settings in `mySettings.py` file are correctly set.

Have a look to [Overview](Overview) for more details.

### OXA (Ofelia XEN Agent).
### 'Directory not empty' error
If users experience this error during VM creation:

    Action create on VM test failed: : [Errno 39] Directory not empty: '/tmp/oxa/hdtest_3382/'

It is most likely due to a wrong configuration of the server, specially `/etc/modules` file. Please, revise XEN installation manual and note that loop module must have `max_loop=64` or higher.

    root@node04:/etc# cat modules 
    # /etc/modules: kernel modules to load at boot time.
    #
    # This file contains the names of kernel modules that should be loaded
    # at boot time, one per line. Lines beginning with "#" are ignored.
    # Parameters can be specified after the module name.

    8021q
    loop max_loop=64

Remember that changes in `/etc/modules` will not take effect until you reboot the system

### XEN server networking: interconnection between two VMs in the same server through data-path is possible, without any OF rule.
Although not _desired_, this is known limitation of the current XEN server network configuration. This is due to the fact that XEN bridges(one per physical interface) are shared among the VMs and are normal Linux bridges (learning switches).

There are plans to deploy openvswitch to do some l2 filtering / enable OF in those bridges, as well as to prevent spoofing, but this is still under discussion inside of OFELIA.