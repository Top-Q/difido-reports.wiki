# Difido Server Integration with JSystem
While Difido is intended to use with various testing framework, it has a strong integration with the [JSystem](https://github.com/Top-Q/jsystem) framework.

**Notice:** The remote difido reporter exists only in JSystem version 6.1.01 and up.

## Server Side
### Building the server from sources
* Download and build the [Difido Server](https://github.com/itaiag/difido-reports/tree/master/difido-server/difido-report-server) project. Notice that you may also need to download and build the [Difido Report Common](https://github.com/itaiag/difido-reports/tree/master/difido-reports-common) project
* After building the Difido Server project copy from the _target_ folder the _difido-reports-server-1.0-SNAPSHOT-jar-with-dependencies.jar_ jar file to a different folder.
* From the root folder of the Difido server project, copy the _docRoot_ to new created folder

### Configuring the server
* The server configuration file is located next to the server jar file. The name of the file is _difido_config.properties_. If no configuration file exists, a new file with default values will be created at the first execution of the server.
* The configuration includes the following fields: 

**base_uri=http://localhost:8080/api/**   -   The folder entry point. Use it to set the server host and port.

**max_execution_idle_time_in_seconds=60**   -   The maximum period of time in seconds in which the server is allowed to be idle before closing the current execution.

**doc_root_folder=docRoot**     -    Location of the static HTML files 



## JSystem Side
* Open JSystem
* Open _Tools>JSystem Properties_
* In the _JSystem Properties_ dialog, click on the _Reporter_ tab and open the _reporter.classes_ property
* While keeping the ctrl button clicked, Select the jsystem.extenstions.report.difido.HtmlReporter
* Select the jsystem.extenstions.report.difido.RemoterHtmlReporter
* Unselect the LevelHtmlTestReporter
* Restart the runner

## Configuring the client side
* After restart a new configuration file will be created in the root folder of JSystem with name **remoteDifido.properties**. Open the file and configure the *host* and *port* of the Difido server.


## Usage
* Change folder to the server folder and type 
> java -jar difido-reports-server-1.0-SNAPSHOT-jar-with-dependencies.jar
* Open the runner and launch your scenario
* Open your browser and navigate to: \<server host\>:\<server port\>
* Click on the execution and browse the reports