This guide considers that the code of Expedient, VT AM and Agent was already modified accordingly. In order to integrate a new VM template with OFELIA LDAP and address schema, these are the steps to follow:

1. Mount the VM image.
2. apt-get install pam_ldap
3. replace the following files of the new image with the ones of a default OFELIA image:
  * /etc/pam.d
  * /etc/pam.conf
  * /etc/nsswitch.conf
  * /etc/nslcd.conf (this one may be missing)
  * /etc/nscd.conf
4. mkdir -p /ofelia/users
5. edit /etc/resolv.conf to have only https://ldap.ibbt.fp7-ofelia.eu
6. Empty any logs or existing users if desired

