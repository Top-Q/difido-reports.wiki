# Difido Server Integration with JSystem
While Difido is intended to use with various testing framework, it has a strong integration with the [JSystem](https://github.com/Top-Q/jsystem) framework.

**Notice:** The remote difido reporter exists only in JSystem version 6.1.01 and up.

## Prerequisite
* Access to the Difido source repository.
* Java JDK installed and the appropriate environment variables configured.
* Maven 3 exists and the appropriate environment variables configured.
* For direct access to the source repository, a Git client is also required.


## Server Side
### Building the server from sources
* Download or clone the [Difido repository](https://github.com/itaiag/difido-reports/tree/master/difido-server) 
* Open your operating system console, change folder to the _difido-reports-common_ and run
````
> mvn clean install
````
* Change folder to _difido-server/difido-report-server_ and run again

~~~~
> mvn clean install
~~~~

* If the build went successfully, the server will be in the target folder of the _difido-report-server_ folder. 

### Configuring the server
* The server configuration files exist the _config_ folder. Open for edit the _difido_config.properties_ file.

~~~~
base.uri=http://localhost:8080/api/    -   The folder entry point. Use it to set the server host and port.
max.execution.idle.time.in.seconds=60  -   The maximum period of time in seconds in which the server is allowed to be idle before closing the current execution.
doc.root.folder=docRoot                -    Location of the static HTML files 
path.data=data/index                   -  Location of the Elasticsearch data
```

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
* To launch the server click on the *run.bat* file that is located in the *bin* folder
* Open the runner and launch your scenario. If the runner is already running, make sure to init the reports.
* Open your browser and navigate to: \<server host\>:\<server port\>
* Click on the execution and browse the reports

## Kibana Integration
* To integrate Kibana, [download](https://www.elastic.co/downloads/kibana) and extract it to your machine
* Launch it by running the *kibana.bat* file that is located in the Kibana bin folder.
* Open your browser and navigate to: \<Kibana host\>:5601
* At the *settings->indices* page, select **report***  as the index name.
* In the *Time-field name*, select the **executionTimestamp** field.