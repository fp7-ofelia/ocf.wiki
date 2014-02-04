> [Home](home) > [Installation and configuration manuals](manuals) > Installation manual

---

The present document describes how to install the whole OFELIA Control Framework package, including Expedient, Opt-in manager, VT AM (including XEN agent). 

##Requirements

* One (or more) GNU/Linux Debian-based distros
  * Developed and ensured to work under Debian 6.0 (<em>Squeeze</em>)
* One (or more) GNU/Linux Debian-based distros to be virtualized by XEN (Virtualization Manager installations only)
* FlowVisor 0.8.1 (in any case **must be < 1.0**) to obtain the switches topology (Opt-in Manager installations only)
* The following packages:
  * Python 2.6
  * Django 1.2.3
  * MySQL server

Note: for non Debian-based distros you shall install components manually since the installation scripts for the OCF upgrading system (a.k.a. OFVER) [1] supports Debian-based distros only.

##Installation procedure for Expedient, Optin and VM Manager

1. Install MySQL server

    ```
    apt-get install mysql-server
    ```

1. For each component create (e.g. expedient) its own database. Use strong passwords.

    ```
    mysql -p
    ```
    ```
    mysql> CREATE DATABASE expedient;
    Query OK, 1 row affected (0.00 sec)
    mysql> GRANT ALL ON expedient.* to userName@127.0.0.1 IDENTIFIED BY 'password';
    Query OK, 0 rows affected (0.00 sec)
    ```

1. If not done already, clone the OCF repository under folder `/opt`:

    ```
    cd /opt
    git clone https://github.com/fp7-ofelia/ocf.git ofelia
    ```
   
    Alternatively you can download the tarball and uncompress it to `/opt`

1. Trigger `OFVER`[1] installation by performing the following as a root user for each component:

    ```
    cd /opt/ofelia/{COMPONENT_NAME}/bin
    ./ofver install
    ```
    Where `{COMPONENT_NAME}` is either: `expedient`, `optin_manager` or `vt_manager`

    The following actions will take place: 
    * Install dependencies
    * Build Certificates (see Note 1)
    * Configure Apache
    * Set file permissions
    * Modify the `localsettings.py` or `mySettings.py` depending on the component being installed
    * Populate database
    
    When installation starts, ofver will ask if it is an OFELIA project installation or not. Select No (`N`) for non OFELIA testbeds.

    _Note1: When installing the component, you will need to create the certificates for the Certification Authority (CA) first and for the server later. Do not use the same Common Name (CN) for both of them, and make sure that the CN you use in the server later certificate (you can use an IP) is the same you then set in the `SITE_DOMAIN` field in the `localsettings.py` file._


##Additional steps per component 
###VM Manager

In order for XEN servers to be managed you need to install the OFELIA XEN Agent Daemon (OXAD) in each an every single server. 

####Procedure to install OXAD

1. Create the directory and clone the repository:

    ```
    mkdir -p /opt/ofelia/oxa
    git clone https://github.com/fp7-ofelia/ocf.git /opt/ofelia/oxa/repository
    ```

    The tree should look like:
    
    ```
    marc@foix:/opt/ofelia/oxa$ tree . -L 1
    └── repository    
    ```

1. Trigger `OFVER`[1] upgrade by performing the following as a root user:

    ```
    cd /opt/ofelia/oxa/repository/vt_manager/src/python/agent/tools
    ./ofver install
    ```

Note1: When installation starts, `ofver` will ask if it is an OFELIA project installation or not, and accordingly `ofver` will download the VMs templates from the proper storage.

##Additional notes

Please have a look to [Manuals](Manuals) for further component configuration.

You can use `-f` force flag on OFVER to force installations/upgrades. Take a look at `./ofver -h` for more details.

##References

* [1] <https://github.com/fp7-ofelia/pypelib/wiki/>