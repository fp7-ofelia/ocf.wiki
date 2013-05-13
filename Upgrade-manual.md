> [Home](home) > [Installation and configuration manuals](manuals) > Upgrade manual

---

## Upgrade procedure

For all the common components {`expedient`, `optin_manager`, `vt_manager`}:

```
cd /opt/ofelia/{COMPONENT_NAME}/bin
./ofver upgrade 
```

or for the OXAD (XEN agent for virtualization purposes):

```
cd /opt/ofelia/oxa/repository/vt_manager/src/python/agent/tools
./ofver upgrade 
```


## Additional notes

Please have a look to [Manuals](Manuals) for further component configuration.

You can use `-f` force flag on OFVER to force installations/upgrades. Take a look at `./ofver -h` for more details.