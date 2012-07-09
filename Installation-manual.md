[Home](home) > [Installation and configuration manuals](manuals) > Installation manual

The present document describes how to install the whole OFELIA Control Framework package, including Expedient, Optin manager, VM AM(including XEN agent). 

##Requirements

* One (or more) GNU/Linux Debian-like* system.
* One (or more) GNU/Linux Debian-like* systems to be virtualized by XEN (For VM Manager installations only).

Note: for none Debian-like OSs you will have to manually install components since OCF ofver-based [1] installation scripts only support Debian-like OSs currently.

##Installation procedure for Expedient, Optin and VM Manager

1. Install mysql server

    ```
    apt-get install mysql-server
    ```

1. For each component create (example expedient) its own database. Use strong passwords.

    ```
    mysql -p
    ```
    ```
    mysql> CREATE DATABASE expedient342;
    Query OK, 1 row affected (0.00 sec)
    mysql> grant all on expedient342.* to userName@127.0.0.1 identified by 'password';
    Query OK, 0 rows affected (0.00 sec)
    ```

1. If not already cloned, clone the OCF repository under folder `/opt/`:

    ```
    cd /opt
    git clone https://github.com/fp7-ofelia/ocf.git ofelia
    ```
   
    Alternatively you can download the tarball and uncompress it to `/opt/`

1. Trigger `ofver`[1] installation by doing for each component:

    ```
    cd /opt/ofelia/{COMPONENT_NAME}/bin
    ./ofver install
    ```
    Where `{COMPONENT_NAME}` is either: `expedient`, `optin` or `vt_manager`

    The following actions will take place: 
    * Install dependencies
    * Build Certificates (see Note 1)
    * Configure Apache
    * Set file permissions
    * Modify the localsettings.py or mySettings.py depending on the component being installed
    * Populate database
    
    When installation starts, ofver will ask if it is an OFELIA project installation or not. Select No (`N`) for non OFELIA testbeds.

    _Note1: When installing the component, you will need to create the certificates for the Certification Authority (CA) first and for the component later. Do not use the same Common Name (CN) for both of them, and make sure that the CN you use in the component later certificate (you can use an IP) is the same you then set in the `SITE_DOMAIN` field in the `localsettings.py` file._


##Additional steps per component 
###VM Manager

In order for XEN servers to be managed you need to install the OFELIA XEN Agent Daemon (OXAD) in each an every single server. 

####Procedure to install OXAD

1. Create the directory and clone the repository:

    ```
    mkdir -p /opt/ofelia/oxa
    git clone https://github.com/fp7-ofelia/ocf.git repository
    ```

    The tree should look like:
    
    ```
    marc@foix:/opt/ofelia/oxa$ tree . -L 1
    └── repository    
    ```

1. Trigger `ofver`[1]:

    ```
    cd /opt/ofelia/oxa/repository/vt_manager/src/python/agent/tools
    ./ofver install
    ```

Note1: When installation starts, `ofver` will ask if it is an OFELIA project installation or not, and accordingly `ofver` will download the VMs templates from the proper storage.

##Additional notes

Please have a look to [Manuals](Manuals) for further component configuration.

You can use `-f` force flag on ofver to force installations/upgrades. Take a look at `./ofver -h` help information for more details.

##References

* [1] <http://code.google.com/p/pypelib/>