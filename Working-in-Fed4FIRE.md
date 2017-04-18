> [Home](home) > Experimenting > Working in Fed4FIRE

---

## Important

### Fed4FIRE has finished. You can find [updated documentation](http://lab.i2cat.net/testbed-openflow-wired/) on Fed4FIRE+.

---

## Introduction

Fed4FIRE is an European project integrating different FIRE+ infrastructures. Among them, you can find the i2CAT and Bristol islands.

### Contact

You may contact for any Fed4FIRE-related queries on the i2CAt island to `carolina.fernandez [at] i2cat.net`.

### First-Level Support (FLS)

The availability status of the OFELIA AMs, among others, can be checked in the Fed4FIRE [FLS monitoring page](https://flsmonitor.fed4fire.eu/).

### Topology of the OFELIA i2CAT island

Here you can find the physical topology offered by the OFELIA island in i2CAT.

**NOTE**: Following this topology, you may select **appropriate switches and ports** to connect with **other islands** or **specific virtualisation servers**. Click to zoom the image.

<a href="https://raw.githubusercontent.com/fp7-ofelia/ocf/gh-pages/images/wiki/ofelia_i2cat_topology.png" target="_blank"><img src="https://github.com/fp7-ofelia/ocf/blob/gh-pages/images/wiki/ofelia_i2cat_topology.png" alt="OFELIA's i2CAT topology"/></a>

## Requesting resources

There are two possible kind of resources being offered in the OFELIA islands: virtualisation nodes (*VTAM*) and OpenFlow resources (*OFAM*). Allowed experimenters may ask for resources by appropriately contacting the GENIv2 or GENIv3 interfaces exposed by the aggregate managers (VTAM or OFAM) and identify specific resources through an [RSpec](http://groups.geni.net/geni/wiki/GENIExperimenter/RSpecs) (resource specification) file.

In order to request the OFELIA resources, a GENI-compliant client shall be used. Some examples:

* [jFed](http://jfed.iminds.be): GUI tool (support drag 'n drop for VTAM, RSpec editor for OFAM)
* [OMNI](https://github.com/fp7-ofelia/ocf/wiki/GENI-usage#quick-introduction-to-omni): CLI tool (explicit command-line passing with RSpec passing)

For a detailed user manual for GENIv2 (_note that the encouraged version is **GENIv3**_), you may have a look at the [OFELIA GENI guides](https://github.com/fp7-ofelia/ocf/wiki/GENI-usage#guides) or the [UnivBris F4F user manual](http://univbrisofeliaf4f.blogs.ilrt.org/user-manual-introduction/).

### jFed

The experimenter shall [register first](http://doc.ilabt.iminds.be/jfed-documentation/getanaccount.html) and either download the appropriate [jFed Experimenter GUI](http://jfed.iminds.be/download) or either use the online version. After that, click on the *General > New* button to start a new experiment.

### Requesting virtualisation nodes in jFed

In the left column, under _Computing Elements_, choose a _Virtual Machine_. Double click on it. In the _General_ tab, choose _i2cat.vtam_ in the _"Select testbed"_ drop-down.

You may choose a specific name for your machine and select an specific server under _Node_ > _Specific node_.

### Requesting OpenFlow resources in jFed

Since the OpenFlow resources are no supported yet through the graphical panel, proceed to the *RSpec Editor* tab in the top and paste/edit there the resource specification according to your needs. Use the *[Sample OFAM GENIv3 RSpec](https://github.com/fp7-ofelia/ocf/wiki/Working_in_Fed4FIRE#ofam-geniv3-rspec)* section for a sample RSpec that requests two ports per datapath/switch, effectively connecting the switches in a linear topology.

#### Editing the OFAM RSpec

You probably want to use a sample OFAM RSpec (see *Sample GENIv3 RSpecs* section below) and edit the following:
* **Datapaths** (switches)
 * Choose specific <u>switches</u> and <u>ports</u> from them.
* **Matching** conditions
 * A <u>VLAN</u> must be chosen. Further matching headers may be used.
* **Controller**
 * The <u>IP address</u> and <u>port</u> where the controller is running.
* **Description**
 * The <u>description</u> of the experiment and the main experimenter's <u>e-mail address</u>.

**NOTE**: _**After sending your OpenFlow request to OFAM, you must wait for the administrator to approve it. If this does not happen in a reasonable time frame, please refer to the contact details in the [Contact section](https://github.com/fp7-ofelia/ocf/wiki/Working_in_Fed4FIRE#contact) and provide us with your slice name and details on the request.**_

## OMNI

The experimenter shall properly [configure](http://trac.gpolab.bbn.com/gcf/wiki/OmniConfigure/Manual) the tool and own a certificate trusted by the OFELIA island where s/he wants to request resources from.

After setting up the GCF (Clearinghouse and OMNI) environment, the experimenter shall:

1. Prepare the RSpec file.
  * See the _RSpecs_ section for examples for both AMs.
2. Using OMNI CLI, send a request to an specific AM with i) a slice name and ii) the RSpec.
  * See the _AM endpoint information_ and the [sample GENI calls through OMNI](https://github.com/fp7-ofelia/ocf/wiki/GENI-usage#quick-introduction-to-omni).

**NOTE:** using the GENIv3 endpoint is highly encouraged at this time.

### AM endpoint information

The AMs expose different XMLRPC APIs that offer either GENIv2 or **GENIv3** methods. You may find them there:

| Island | AM | GENI version | Endpoint URL |
|:------:|:-------------:|:-------------:|:-----:|
| i2CAT | OFAM | v2 | https://137.222.204.27:5005/xmlrpc/sfa/ |
| i2CAT | OFAM | v3 | https://137.222.204.27:5005/xmlrpc/geni/3/ |
| i2CAT | VTAM | v2 | https://137.222.204.27:5001/xmlrpc/sfa/ |
| i2CAT | VTAM | v3 | https://137.222.204.27:5001/xmlrpc/geni/3/ |
| UnivBris | FOAM | v2 | https://137.222.204.27:3626/sfa/2/ |
| UnivBris | FOAM | v3 | *--- Unavailable ---* |
| UnivBris | VTAM | v2 | https://137.222.204.27:8445/xmlrpc/sfa/ |
| UnivBris | VTAM | v3 | https://137.222.204.27:8445/xmlrpc/geni/3/ |

### Sample OMNI calls

To have a look on the syntax of the OMNI commands, check [the quick introduction to OMNI](https://github.com/fp7-ofelia/ocf/wiki/GENI-usage#quick-introduction-to-omni) wiki page. Note that using commands and [RSpecs for GENIv3](https://github.com/fp7-ofelia/ocf/wiki/GENI-usage#geniv3) is highly encouraged.

### Requesting virtualisation nodes in OMNI

The virtual machines (VMs) are requested through a simple RSpec which is passed to OMNI. Refer to the *[Sample VTAM GENIv3 RSpec](https://github.com/fp7-ofelia/ocf/wiki/Working_in_Fed4FIRE#vtam-geniv3-rspec)* section for a sample RSpec that requests two virtual machines, each in a different server.

### Requesting OpenFlow resources in OMNI

Similarly as in jFed, the OpenFlow resources shall be requested by means of an RSpec file. Use the *[Sample OFAM GENIv3 RSpec](https://github.com/fp7-ofelia/ocf/wiki/Working_in_Fed4FIRE#ofam-geniv3-rspec)* section for a sample RSpec that requests two ports per datapath/switch, effectively connecting the switches in a linear topology. Afterwards, refer to the *[editing the RSpec](https://github.com/fp7-ofelia/ocf/wiki/Working_in_Fed4FIRE#editing-the-ofam-rspec)* section to know which fields should be modified.

**NOTE**: _**After sending your OpenFlow request to OFAM, you must wait for the administrator to approve it. If this does not happen in a reasonable time frame, please refer to the contact details in the [Contact section](https://github.com/fp7-ofelia/ocf/wiki/Working_in_Fed4FIRE#contact) and provide us with your slice name and details on the request**_.

### Sample GENIv3 RSpecs

Below you can find some samples for GENIv3 RSpecs for the VMs (*VTAM*) and to define the FlowSpace for your OpenFlow resources (*OFAM*).

#### VTAM GENIv3 RSpec

```
<?xml version="1.0" encoding="UTF-8"?>
<rspec  xmlns="http://www.geni.net/resources/rspec/3"
        xmlns:xs="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:emulab="http://www.protogeni.net/resources/rspec/ext/emulab/1"
        xs:schemaLocation="http://www.geni.net/resources/rspec/3/request.xsd"
        type="request">
  <node client_id="ControllerAtVerdaguer" component_id="urn:publicid:IDN+ocf:i2cat:vtam+node+Verdaguer" component_manager_id="urn:publicid:IDN+ocf:i2cat:vtam+authority+cm" exclusive="true">
      <sliver_type name="emulab-xen">
        <emulab:xen cores="1" ram="512" disk="8"/>
        <disk_image name="urn:publicid:IDN+wall2.ilabt.iminds.be+image+emulab-ops//DEB60_64-VLAN"/>
     </sliver_type>
  </node>
  <node client_id="ReceiverAtRodoreda" component_id="urn:publicid:IDN+ocf:i2cat:vtam+node+Rodoreda" component_manager_id="urn:publicid:IDN+ocf:i2cat:vtam+authority+cm" exclusive="true">
      <sliver_type name="emulab-xen">
        <emulab:xen cores="1" ram="512" disk="8"/>
        <disk_image name="urn:publicid:IDN+wall2.ilabt.iminds.be+image+emulab-ops//DEB60_64-VLAN"/>
     </sliver_type>
  </node>
</rspec>
```

#### OFAM GENIv3 RSpec

```
<?xml version='1.0'?>
<rspec generated="2015-07-09T16:24:28.327+02:00"
    generated_by="jFed RSpec Editor" type="request"
    xmlns="http://www.geni.net/resources/rspec/3"
    xmlns:client="http://www.protogeni.net/resources/rspec/ext/client/1"
    xmlns:delay="http://www.protogeni.net/resources/rspec/ext/delay/1"
    xmlns:emulab="http://www.protogeni.net/resources/rspec/ext/emulab/1"
    xmlns:jfed="http://jfed.iminds.be/rspec/ext/jfed/1"
    xmlns:jfed-command="http://jfed.iminds.be/rspec/ext/jfed-command/1"
    xmlns:jfed-ssh-keys="http://jfed.iminds.be/rspec/ext/jfed-ssh-keys/1"
    xmlns:jfedBonfire="http://jfed.iminds.be/rspec/ext/jfed-bonfire/1"
    xmlns:openflow="http://www.geni.net/resources/rspec/ext/openflow/3"
    xmlns:sharedvlan="http://www.protogeni.net/resources/rspec/ext/shared-vlan/1"
    xmlns:xs="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.geni.net/resources/rspec/3             http://www.geni.net/resources/rspec/3/request.xsd             http://www.geni.net/resources/rspec/ext/openflow/3             http://www.geni.net/resources/rspec/ext/openflow/3/of-resv.xsd">
    <openflow:sliver description="OF request example" email="my-email@some-mail.com">
        <openflow:controller type="primary" url="tcp:80.70.60.50:6633"/>
        <openflow:group name="MyOwnGroup">
            <openflow:datapath
                component_id="urn:publicid:IDN+openflow:ocf:i2cat:ofam+datapath+00:10:00:00:00:00:00:01"
                component_manager_id="urn:publicid:IDN+openflow:ocf:i2cat:ofam+authority+cm" dpid="00:10:00:00:00:00:00:01">
                <openflow:port name="GBE0/3" num="3"/>
                <openflow:port name="GBE0/12" num="12"/>
            </openflow:datapath>
            <openflow:datapath
                component_id="urn:publicid:IDN+openflow:ocf:i2cat:ofam+datapath+00:10:00:00:00:00:00:02"
                component_manager_id="urn:publicid:IDN+openflow:ocf:i2cat:ofam+authority+cm" dpid="00:10:00:00:00:00:00:02">
                <openflow:port name="GBE0/3" num="3"/>
                <openflow:port name="GBE0/4" num="4"/>
            </openflow:datapath>
            <openflow:datapath
                component_id="urn:publicid:IDN+openflow:ocf:i2cat:ofam+datapath+00:10:00:00:00:00:00:03"
                component_manager_id="urn:publicid:IDN+openflow:ocf:i2cat:ofam+authority+cm" dpid="00:10:00:00:00:00:00:03">
                <openflow:port name="GBE0/1" num="1"/>
                <openflow:port name="GBE0/2" num="2"/>
            </openflow:datapath>
            <openflow:datapath
                component_id="urn:publicid:IDN+openflow:ocf:i2cat:ofam+datapath+00:10:00:00:00:00:00:04"
                component_manager_id="urn:publicid:IDN+openflow:ocf:i2cat:ofam+authority+cm" dpid="00:10:00:00:00:00:00:04">
                <openflow:port name="GBE0/2" num="2"/>
                <openflow:port name="GBE0/5" num="5"/>
            </openflow:datapath>
            <openflow:datapath
                component_id="urn:publicid:IDN+openflow:ocf:i2cat:ofam+datapath+00:10:00:00:00:00:00:05"
                component_manager_id="urn:publicid:IDN+openflow:ocf:i2cat:ofam+authority+cm" dpid="00:10:00:00:00:00:00:05">
                <openflow:port name="GBE0/4" num="4"/>
                <openflow:port name="GBE0/12" num="12"/>
            </openflow:datapath>
        </openflow:group>
        <openflow:match>
            <openflow:use-group name="MyOwnGroup"/>
            <openflow:packet>
                <openflow:dl_vlan value="1295"/>
            </openflow:packet>
        </openflow:match>
    </openflow:sliver>
</rspec>
```