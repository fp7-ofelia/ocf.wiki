> [Home](home) > [Installation and configuration manuals](manuals) > OFAM configuration

---
First of all, thanks to Nick Bastin for gracefully supplying the base for this open-source OpenFlow Aggregate Manager. For info regarding the specific FOAM version that is developed for OFELIA, please contact me (Vasileios Kotronis). In the case of errors/omissions in this guide I take full responsibility and welcome your feedback for improving further.

**Installation and Configuration of the development FOAM component**

1. git clone the ocf github repo in a folder named e.g. "foam_repo"

2. git checkout foamintegration

3. cd foam_repo/ocf/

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

11. if everything went ok you should be able to see foam running: sudo service foam status will return that foam is running

12. now you can use the foamctl tool/cli to control foam, slice-allocation etc.
for foamctl: just run foamctl and check the available calls. You can use it to set flowvisor-info for your island, etc.

13. for more configuration options: https://openflow.stanford.edu/display/FOAM/Configuration+Options

14. Setup email configuration: (optional)
(Note that you don't have to set a value for Reply-To: unless you want it to be different from the From: address for some reason.)
foamctl config:setup-email
Password: <admin password> 
Admin email:                  
SMTP Server: 
From: 
Reply-To:

**NOTE: Make sure port 3626 is reachable by experimenters (i.e. isn't blocked by network firewalls, iptables, etc).**

**MAIN FOAM home: https://openflow.stanford.edu/display/FOAM/Home**