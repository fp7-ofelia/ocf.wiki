# Development
OCF project is open for external contributions. If you are willing to get involved To get involved, just contact any of the members of the team.

### Roadmap
Roadmap can be found [here](https://github.com/fp7-ofelia/ocf/issues/milestones)
### ChangeLog
Please refer to the [ChangeLog](https://github.com/fp7-ofelia/ocf/blob/ofelia.stable/ChangeLog) file located in the source code for details.

# Current software architecture
![Architecture](http://fp7-ofelia.github.com/ocf/images/wiki/current_arch.png)

Disclaimer: TCP ports shown are for a typical installation.

## EXPEDIENT
**Northbound Interface:** WEB UI, accesible at https://EXPEDIENT_URL

**Southbound Interfaces:**
* HTTPS + XMLRPC, exported to the VT Manager at https://EXPEDIENT_URL/xmlrpc/vt_am
* HTTPS + XMLRPC, exported to the Opt-in Manager at https://EXPEDIENT_URL/xmlrpc/ and https://EXPEDIENT_URL/open/xmlrpc

## VM MANAGER
**Northbound Interfaces:**
* WEB UI, accesible at https://VM_MANAGER_URL:8445
* HTTPS + XMLRPC, accesible at https://VM_MANAGER_URL:8445/xmlrpc/plugin

**Southbound Interface:** 
* HTTPS + XMLRPC, https://VM_MANAGER_URL:8445/xmlrpc/agent

### Agent
**Northbound Interface:**
* HTTPS + XMLRPC, accesible at https://SERVER_URL:9229

## OPT-IN MANAGER
**Northbound Interfaces:**
* WEB UI, accesible at https://OPTIN_MANAGER_URL:8443
* HTTPS + XMLRPC, accesible at https://OPTIN_MANAGER_URL:8443/xmlrpc/xmlrpc

**Southbound Interface:**
* HTTPS + XMLRPC, Not yet implemented. It will be used to attend FlowVisor callbacks

# ChangeLog
Please refer to the [ChangeLog](https://github.com/fp7-ofelia/ocf/blob/ofelia.stable/ChangeLog) file located in the source code for details.