> [Home](home) > [Installation and configuration manuals](manuals) > OFAM configuration

---

##`localsettings.py` configuration options (common)

###General parameters

| FLAG | Values | Comments |
|:-----------|------------:|:------------:|
| `SITE_DOMAIN`       | String | Expedient host domain name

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