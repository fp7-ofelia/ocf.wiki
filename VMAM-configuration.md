> [Home](home) > [Installation and configuration manuals](manuals) > VMAM configuration

---

##`mySettings.py` configuration options (common)

###General parameters

| FLAG | Values | Comments |
|:-----------|------------:|:------------:|
| `ISLAND_NAME`       | String | Island/testbed name. Shown on the upper right corner of the Web frontend
| `VTAM_IP`       | String | VM AM host domain name/IP
| `VTAM_PORT`       | String | WebUI and XMLRPC TCP port (default:8445)
| `XMLRPC_USER`       | String | XMLRPC interface username 
| `XMLRPC_PASS`       | String | XMLRPC interface username's password 

###Root (Island Manager) account information
| FLAG | Values | Comments |
|:-----------|------------:|:------------:|
| `ROOT_USERNAME`       | String | VM AM's root username
| `ROOT_PASSWORD`       | String | VM AM's root password
| `ROOT_EMAIL`       | String | VM AM's root email

###Database parameters
| FLAG | Values | Comments |
|:-----------|------------:|:------------:|
| `DATABASE_USER`       | String | MySQL username
| `DATABASE_PASSWORD`       | String | MySQL password
| `DATABASE_HOST`       | String | MySQL host (e.g. 127.0.0.1)
| `DATABASE_NAME`       | String | VM AM database name.

## Configure Agent on virtualized servers
The configuration of the Agent is performed during the installation. The only important parameter to take into account is the `XMLRPC_PASSWORD`, which is set during installation, and will be required when adding Servers to the Virtualization Aggregate Manager, in next section.

## VM AM GUI procedures

### Add Ethernet/IP Ranges to the Virtualization Aggregate Manager
Servers currently in order to create VMs MUST have one available range (pool) of MAC addresses and IPs. This, in a common configuration, means that at least one global IP and MAC range is needed to be defined. Take a look at next section for details.

**Global vs. non-global ranges**

By default servers use ranges tagged as global without having to do any kind of configuration to the server (subscription). In other words, if they are not subscribed to any range in particular, they will use all the global ranges to obtain MACs and IPs, in a random order.

However, if the servers subscribe to one or more ranges, regardless of its nature (whether if they are global or not), VMs will be created from addresses contained only in the pool of subscribed ranges (in a random manner).

The global flag, accordingly, should be disabled by those ranges that are particular to one server, and that do not apply to the rest of the servers (for instance a local testing server out of the addressing of the testbed). In general, servers should use global ranges for simplicty and since they do not need this mechanism.

Remember that subscription to MAC ranges does not imply nor has any effect to IPv4 subscription to ranges (they are completely independent).

Take this into account while defining the ranges and configure the servers.

**Creating the ranges...**

From the UI Dashboard click on Network Settings IPv4 ranges and Create range to define a new IPv4 range. 
The parameters of the IPv4 Range will be used to configure the VMs networking, this is, they will use the Mask, GW and DNSs of the range which provides the IP.

Create as many ranges as needed. For IPv4 ranges

* _Range name_: Name to identify the range.
* _Global range_: Global/Not Global flag.
* _Range start Ip_: Beggining of the range.
* _Range end Ip_: End of the range.
* _Network mask_: Network mask to apply over the IPs.
* _Gw_: IP address of the default gateway for the VMs.
* _Dns1_: In OFELIA installations it is important the first DNS to be the OFELIA internal DNS (currently 10.216.24.2).
* _Dns2_

For Ethernet Ranges, the only parameters are:

* _Range name_
* _Global range_
* _Start Mac Address_: In OFELIA installations MACs have to be in the range 02:0Y:XX:XX:XX:XX, where Y is the island identifier, as agreed in WP4. Refer to WP4 documentation for details.
* _End Mac Address_

When necessary, you can add Exceptions to this ranges.

After they have been set -and in the case you need specially addressing schema for a specific server- you can edit the server to subscribe it to specific ranges.

### Add servers in the Virtualization Aggregate Manager
Create a server from the _Add a server_ link in the Dashboard or in the _Administrate Servers_ page.

* _UUID_: Automatically generated.
* _Enabled_: Uncheck if you want to add the server but not make it available for use.
* _Name_: Server name
* _OS Type_: Server's OS type
* _OS Distribution_: Server's OS type
* _OS Version_: Server's OS version
* _Virtualization Technology_: hypervisor running in the server
* _URL of the Server Agent_: URL where the Agent daemon in the Server is listening. It should be `https://DOMAIN_NAME:PORT/`, default PORT is `9229`.

## GENIv3

### Statistics of free VMs per server

The advertisement RSpec of VTAM returns a list of free VMs (or "*slots*") per server. This requires direct SSH connection to the virtualization servers where XEN and OXAD are installed.

**Requirements**:
* Generate pair of public/private keys and copy private key (default file under `$OCF_PATH`: "*/opt/ofelia/server_id_rsa*"):

    ```
    ssh-keygen -t rsa # Interact with program to generate keys
    cp -p ~/id_rsa /opt/ofelia/server_id_rsa
    ```
* Ensure proper configuration in file "*vt_manager/src/python/vt_manager/communication/geni/v3/utils/server_stats.py*" (location of the server's private key and SSH port of virtualization servers):

    ```
    server_ssh_port = 7373
    priv_key_path = "/opt/ofelia/server_id_rsa"
    ``` 