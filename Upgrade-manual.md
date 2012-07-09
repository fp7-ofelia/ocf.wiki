[Home](home) > [Installation and configuration manuals](manuals) > Upgrade manual

## Upgrade procedure

For all the components the upgrade procedure is the following:

```
cd /opt/ofelia/{COMPONENT_NAME}/bin
./ofver upgrade 
```
or for the OXAD:
```
cd /opt/ofelia/oxa/repository/vt_manager/src/python/agent/tools
./ofver upgrade 
```


## Additional notes

You can use `-f` force flag on ofver to force installations/upgrades. Take a look at `./ofver -h` help information for more details.
