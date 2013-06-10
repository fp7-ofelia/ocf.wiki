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
| `ROOT_USERNAME`       | String | Optin's root username
| `ROOT_PASSWORD`       | String | Optin's root password
| `ROOT_EMAIL`       | String | Optin's root email. **This mail will be used to send notifications**

###Database parameters
| FLAG | Values | Comments |
|:-----------|------------:|:------------:|
| `DATABASE_USER`       | String | MySQL username
| `DATABASE_PASSWORD`       | String | MySQL password
| `DATABASE_HOST`       | String | MySQL host (e.g. 127.0.0.1)
| `DATABASE_NAME`       | String | Optin database name.


## GUI procedures

### Configuring connection with Expedient
From the Manage Website button two actions should be performed:

Set Clearinghouse: This sets the username/password which the Clearinghouse (Expedient) will use to authenticate against Optin Manager when it uses the XMLRPC interface. Just set:

* _Username_
* _Password_

Remember the previous data to set the username and password for the AM in Expedient

Set FlowVisor: This sets the parameters required to communicate with the FlowVisor:

* _FV Name_: Name to identify this FlowVisor instance.
* _Username_: Username to use to access the FlowVisor (set during FlowVisor installation)
* _Password_: Password to use to access the FlowVisor (set during FlowVisor installation)
* _Server URL_: URL of the FlowVisor's XMLRPC interface. It should be `https://DOMAIN_NAME:PORT/xmlrpc/`, default port is 8080. Notice that `DOMAIN_NAME` can be an IP address as long as it matches the certificate's Common Name of the server where FlowVisor is running.

### Handling Expedient Flowspace requests

If properly configured, Optin manager will send an email to the Root email once a new request comes from the Expedient. Requests coming from Expedient do **NOT** appear on the "Request list". To see them you have to go to _Administrate Flowspace_ > _Add rule_.

---
#development OFAM (FOAM)
First of all, thanks to Nick Bastin for gracefully supplying the base for this open-source OpenFlow Aggregate Manager. For info regarding the specific FOAM version that is developed for OFELIA, please contact me (Vasileios Kotronis). In the case of errors/omissions in this guide I take full responsibility and welcome your feedback for improving further.

**Installation and Configuration of the development FOAM component**

1. git clone the ocf github repo in a folder named e.g. "foam_repo"

2. git checkout foamintegration

3. cd foam_repo/ocf/foam

4. you will now see the main foam folder if the checkout was successful

5. now run: sudo install.py

6. Agree to install foam without verification:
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
if everything went ok you should see a foam folder under the /opt directory.

7. sudo wget http://www.pgeni.gpolab.bbn.com/ca-cert/pgeni.gpolab.bbn.com.pem -O /opt/foam/etc/gcf-ca-certs/pgeni.gpolab.bbn.com.pem
...and/or any other root certs you might want - place them all in /opt/foam/etc/gcf-ca-certs/...

8. sudo foamctl admin:bundle-certs

9. sudo rm /etc/nginx/sites-enabled/default

10. Start the services
sudo service nginx start (if not already running)
sudo service foam start

11. if everything went ok you should be able to see foam running: sudo service foam status will return that foam is running. Foam should be installed by now under the /opt/foam repository.

12. now you can use the foamctl tool/cli to control foam, slice-allocation etc.
for foamctl: just run foamctl and check the available calls. You can use it to set flowvisor-info for your island, etc. To access a configuration value: foamctl config:get-value --key ...
To set a configuration value: foamctl config:set-value --key ... --value ...
To start with, you need to edit the geni.site-tag value as follows:
foamctl config:set-value --key geni.site-tag --value fp7-ofelia.eu:ocf

13. for more configuration options: https://openflow.stanford.edu/display/FOAM/Configuration+Options

14. Setup email configuration: (optional)
(Note that you don't have to set a value for Reply-To: unless you want it to be different from the From: address for some reason.)
foamctl config:setup-email
Password: <admin password> 
Admin email:                  
SMTP Server: 
From: 
Reply-To:

**NOTE: Make sure port 3626 is reachable by experimenters (i.e. isn't blocked by network firewalls, iptables, etc). In case of problems, first check the log files under /opt/foam/log, especially the foam.log. If needed, deletion of the /opt/foam repository and re-installation starting from step 5 will
fix most major issues (/opt/foam/db backup is strongly recommended beforehand)**

**MAIN FOAM home: https://openflow.stanford.edu/display/FOAM/Home**

### GUI procedures

#### Configuring connection with Expedient

TBA (the procedure does not significantly differ from the classic Expedient-Optin AM interaction,
since only the new credentials need to be put on the Expedient AM management page and the new URL needs
to be configured)) 