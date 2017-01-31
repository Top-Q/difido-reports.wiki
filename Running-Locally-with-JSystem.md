# Getting Started with Difido for JSystem

While Difido is intended to use with various testing framework, it has a strong integration with the [JSystem](https://github.com/Top-Q/jsystem) framework.

An example project can be viewed [here](https://github.com/Top-Q/difido-reports/tree/master/examples/jsystem-example)

**Notice:** The remote difido reporter exists only in JSystem [[version 6.1.03|https://github.com/Top-Q/jsystem/releases]] and up.


## Local Difido Reporter

The Difido binder for JSystem is already included in JSystem. In JSystem 6.1.04, the local Difido reports are activated by default, so there is not need for the following steps.

### Adding the Local Difido Reporter

* Open JSystem
* Open _Tools>JSystem Properties_
* In the _JSystem Properties_ dialog, click on the _Reporter_ tab and open the _reporter.classes_ property
* While keeping the ctrl button clicked, Select the jsystem.extenstions.report.difido.HtmlReporter
* If selected, unselect the LevelHtmlTestReporter
* Restart the runner

### Configuring Local Reporter

There is not much to be configured in the local reporter. After the first run, the file *difido.properties* will be created. In this file you can configure that test with error statuses will be configured also as failures. 

## Remote Difido Reporter

The remote Difido reporter allows connection to the Difido server

### Adding the Remote Difido Reporter

* Open JSystem
* Open _Tools>JSystem Properties_
* In the _JSystem Properties_ dialog, click on the _Reporter_ tab and open the _reporter.classes_ property
* Select the jsystem.extenstions.report.difido.RemoteHtmlReporter
* If selected, unselect the LevelHtmlTestReporter
* Still in the _JSystem Properties_ dialog, click on the _New Features_ tab and open the _add.generic.tabs_ property
* Select the _jsystem.treeui.genericTabs.RemoteDifidoPropertiesTab_ 
* Restart the runner

### Configuring the Remote Difido Reporter

* After restart a new configuration file will be created in the root folder of JSystem with name **remoteDifido.properties**. You can configure the server details directly by editing the file, or, if you find it more convenient, a new tab is also added to JSystem **Remote Difido Properties**. 
Configure the _host_ and _port_ of the Difido server.

More information about how to configure remote Difido connection can be found in the [[client configuration|Client-Configuration]] section.
