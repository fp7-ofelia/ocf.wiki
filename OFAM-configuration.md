> [Home](home) > [Installation and configuration manuals](manuals) > OFAM configuration

---

#current production OFAM

##`localsettings.py` configuration options (common)

###General parameters

| FLAG | Values | Comments |
|:-----------|------------:|:------------:|
| `SITE_DOMAIN`       | String | Opt-in host domain name

###Root (Island Manager) account information
| FLAG | Values | Comments |
|:-----------|------------:|:------------:|
| `ROOT_USERNAME`       | String | Opt-in's root username
| `ROOT_PASSWORD`       | String | Opt-in's root password
| `ROOT_EMAIL`       | String | Opt-in's root email. **This mail will be used to send notifications**

###Database parameters
| FLAG | Values | Comments |
|:-----------|------------:|:------------:|
| `DATABASE_USER`       | String | MySQL username
| `DATABASE_PASSWORD`       | String | MySQL password
| `DATABASE_HOST`       | String | MySQL host (e.g. 127.0.0.1)
| `DATABASE_NAME`       | String | Opt-in database name.


## GUI procedures

### Configuring connection with Expedient
From the Manage Website button two actions should be performed:

1. Set Clearinghouse: This sets the username/password which the Clearinghouse (Expedient) will use to authenticate against Opt-in Manager when it uses the XMLRPC interface. Just set:
   * _Username_
   * _Password_

  Remember the previous data to set the username and password for the AM in Expedient

2. Set FlowVisor: This sets the parameters required to communicate with the FlowVisor:
  * _FV Name_: Name to identify this FlowVisor instance.
  * _Username_: Username to use to access the FlowVisor (set during FlowVisor installation)
  * _Password_: Password to use to access the FlowVisor (set during FlowVisor installation)
  * _Server URL_: URL of the FlowVisor's XMLRPC interface. It should be `https://DOMAIN_NAME:PORT/xmlrpc/`, default port is 8080. Notice that `DOMAIN_NAME` can be an IP address as long as it matches the certificate's Common Name of the server where FlowVisor is running.

### Handling Expedient Flowspace requests

If properly configured, Opt-in manager will send an email to the Root email once a new request comes from the Expedient. Requests coming from Expedient do **NOT** appear on the "Request list". To see them you have to go to _Administrate Flowspace_ > _Add rule_.

---

# Development OFAM (FOAM)
First of all, thanks to Nick Bastin for gracefully supplying the base for this open-source OpenFlow Aggregate Manager. For info regarding the specific FOAM version that is developed for OFELIA, please contact me (Vasileios Kotronis). In the case of errors/omissions in this guide I take full responsibility and welcome your feedback for improving further.

### Installation and configuration of the development FOAM component

1. Clone the OCF GitHub repo in a folder named e.g. "foam_git_repo":
```
git clone git://github.com/fp7-ofelia/ocf.git foam_git_repo
```

2. Choose the FOAM branch and move into the code
```
cd foam_git_repo
git checkout foamintegration
```
Note: this is the git repo copy with the most recent version of FOAM.
In case something changes, pulling the alteration from git here and copying them
to the main foam working folder (under /opt/foam) or simply reinstalling the software
will suffice.

  You will now see the main FOAM folder if the git checkout was successful
  ```
cd foam
  ```

3. Install FOAM:
```
sudo python install.py
```
And agree ('y') to install required packages without verification:
```
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following extra packages will be installed:
  libxmlsec1 libxmlsec1-openssl libxslt1.1 nginx python-dateutil python-m2crypto python-pip python-pkg-resources python-setuptools xmlsec1
Suggested packages:
  python-distribute python-distribute-doc
The following NEW packages will be installed:
  foam libxmlsec1 libxmlsec1-openssl libxslt1.1 nginx python-dateutil python-m2crypto python-pip python-pkg-resources python-setuptools xmlsec1
0 upgraded, 11 newly installed, 0 to remove and 51 not upgraded.
Need to get 1,550kB of archives.
After this operation, 5,444kB of additional disk space will be used.
Do you want to continue [Y/n]? 
WARNING: The following packages cannot be authenticated!
foam
Install these packages without verification [y/N]? y
```
    If everything went OK you should see the FOAM folder under `/opt`.
    Otherwise make sure you install previously the required packages.

4. Download the following root certificates and/or ant other you might need and place them all under `/opt/foam/etc/gcf-ca-certs/`:
```
sudo wget http://www.pgeni.gpolab.bbn.com/ca-cert/pgeni.gpolab.bbn.com.pem -O /opt/foam/etc/gcf-ca-certs/pgeni.gpolab.bbn.com.pem
```

5. Rebuild the nginx CA cert bundle:
```
sudo foamctl admin:bundle-certs
```

6. Remove the symlink to the default nginx site (if you're not running it intentionally):
```
sudo rm /etc/nginx/sites-enabled/default
```

7. Start the services
```
sudo service nginx start # (if not already running)
sudo service foam start
```

8. If everything went OK you should be able to:
    * See FOAM running: `sudo service foam status`
    * See it installed by now under `/opt/foam` (main working folder for FOAM)

9. Now you can use the foamctl tool/cli to control FOAM, slice-allocation etc.
  * For FOAM control: just run `foamctl` and check the available calls.
      * **Note**: default password is _admin_
  * The following commands allow to access and set configuration values and are needed to begin working :
      * In general, to get a configuration value: `foamctl config:get-value --key ...`
      * In general, to set a configuration value: `foamctl config:set-value --key ... --value ...`
      * To start with, set FlowVisor info for your island (`foamctl config:set-flowvisor-info`). First make sure that FlowVisor is running, this is needed so that you can use the FlowVisor methods (like ping) later.
The cli will ask the hostname (e.g. localhost), XML port (default=8080) and JSON port (default=8081) that FlowVisor listens to. For the hostname simply pinpoint the machine on which FlowVisor runs.
      * Next, edit the geni.site-tag value as follows: 
`foamctl config:set-value --key geni.site-tag --value fp7-ofelia.eu:ocf` . This is needed for the production of OFELIA-compatibe rspecs within our FOAM version, and it identifies that FOAM is installed
on an OFELIA island running OCF. If this is not the case, contact us for more details on how to proceed.
      * In case you are not sure about the arguments you can supply to each foamctl command, please check the native script at `/usr/local/bin/foamctl`

10. [Optional] Setup email configuration: note that you don't have to set a value for _Reply-To:_ unless you want it to be different from the _From: address_ for some reason
```
foamctl config:setup-email
Password: <admin password> 
Admin email:                  
SMTP Server: 
From: 
Reply-To:
```

11. **Note**: make sure port 3626 is reachable by experimenters (i.e. isn't blocked by network firewalls, iptables, etc). In case of problems, first check the log files under `/opt/foam/log`, especially the `foam.log`. If needed, deletion of the `/opt/foam` repository and re-installation starting from step 3 (after pulling  the latest git bug-fixes) will fix most major issues (backup of `/opt/foam/db` is strongly recommended beforehand).

#### Want to know more about FOAM?

These pages may be useful:
* MAIN FOAM home: https://openflow.stanford.edu/display/FOAM/Home
* For more configuration options: https://openflow.stanford.edu/display/FOAM/Configuration+Options
* FOAM FAQ: https://openflow.stanford.edu/display/FOAM/FAQ
* The default FOAM installation: https://openflow.stanford.edu/pages/viewpage.action?pageId=7045226

### GUI procedures - Configuring connection between FOAM and Expedient

0. Make sure that nginx and foam are running properly.

1. First, edit the `UNALLOWED VLANS` list under `/opt/foam/lib/foam/ofeliasettings/vlanset.py`, and put there (in the form of a list) the vlans that are not allowed at your installation site. Afterwards, restart the foam service.

2. On the main expedient administrative page, add a new Aggregate Manager of type OpenFlow, and on the consequent edit page supply its name, description, geographic location (attention: AMs within the same island must share the exact same location), whether the agregate is available or not, the username (default=foamadmin), FOAM's password, the FOAM API URL (e.g. `https://localhost:3626/core/legacyexpedientapi/xmlrpc/`), and disable the verify certs option. Then update the OFAM.

3. Now your users can add the FOAM OFAM in their projects and slices and use it to reserve OpenFlow resources. Creating, starting, updating, stopping and deleting slice functions have been tested in virtual testing environments. Using foamctl, you (the admin) can see these slices, approve or reject them and many other things. Note, that using the geni terminology applied on FOAM you handle everything as "slivers", meaning that you need to use the geni methods for handling slivers. For more information per sliver, corresponding to a slice, check the method for showing per sliver info. Right now, the old optin manager's functionality can be fully handled by OFAM, including VLAN admin stamping. Mail notifications are also enabled.
Lastly, regarding the OpenFlow network topology callback, due to issues with FlowVisor the simplest thing to do for now as an admin is to periodically update your FOAM instance (this will pull the most recent topology that FlowVisor sees and will update the Expedient slice visualization page). The OFELIA team will look for a way around the async topology callback notification issue. The patch is on the way after we solve some credential handling issues.

4. More options for admins to handle slices will be added on demand. For more clarifications, stay tuned or feel free to contact me (kotronis@tik.ee.ethz.ch).