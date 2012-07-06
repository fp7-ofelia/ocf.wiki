[Home](home) > [Installation and configuration manuals](manuals) > OFAM configuration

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