OFELIA Control Framework ( **OCF** ) is a **set of software tools for testbed management**. It controls experimentation life-cycle; reservation, instantiation, configuration, monitoring and uninistantiation.

Features:

* Full software stack: frontend, clearinghouse and resources managers (AMs)
* Support for mangement of **Openflow**, **Virtual Machines** (currently XEN) and **Emulab** resources.

OCF is currently deployed in [OFELIA FP7](http://www.fp7-ofelia.eu) project testbed, the European Openflow testbed. The ideas behind its architecture are heavily influenced by the experience of other testbed management tools and GENI architectural concepts. Take a look at [Overview](wiki/Overview) section for more details.

## Wiki contents

###Using OCF
* [Overview](wiki/Overview)

 ####as an administrator
 * [Installation and configuration manuals](wiki/Manuals) 
 * [Operational troubleshooting](wiki/Operational troubleshooting) 
 * [Theme Manager - Install custom themes for OCF](wiki/Theme manager)

 ####as an experimenter
 * [User guide](https://alpha.fp7-ofelia.eu/doc/index.php/Working_with_the_OFELIA_Control_Framework)

###Contributing to OCF
* [Development wiki](wiki/Development) 
* [Issue tracker](issues) and [Roadmap](wiki/roadmap) 


## Authorship
OFELIA Control Framework is being in actively developed and used as the production CF by [OFELIA FP7 project](http://www.fp7-ofelia.eu) testbed, within activities of WP5.

Expedient and Opt-In Manager were adapted from software gracefully provided by Stanford University.

### Contact

Contact { marc.sune | leonardo.bergesio | carlos.bermudo | carolina.fernandez } @ i2cat.net for further information.

### Related software projects
* The [PyPElib](http://code.google.com/p/pypelib/) library is a small library to help to build rule-based Policy Engine(s) within a certain scope of action.
* The [ofver](http://code.google.com/p/ofver) tool/library is used in OCF package to automate installation and upgrade procedures.

### License
OCF is released under BSD license