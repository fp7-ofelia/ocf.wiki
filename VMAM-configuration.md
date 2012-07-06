[Home](home) > [Installation and configuration manuals](manuals) > VMAM configuration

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
