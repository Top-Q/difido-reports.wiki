# Getting Started

## Installation Prerequisite

* Java 8

## Folder Structure

~~~~
Difido server
├───bin             --> Launching and stopping scripts
├───config          --> Configuration files 
├───data            --> Elasticsearch data. Including Kibana data if connected
├───docRoot         --> Web view
│   ├───css
│   ├───images
│   └───js
│   └───reports     --> The HTML reports and the metadata
├───lib             --> Main jar including all the dependencies
├───log             --> Log files
└───plugin          --> Plugins folder
~~~~

## Running the Server
[[Download | https://github.com/Top-Q/difido-reports/releases]] and extract the server to your machine 

Start the server by running the script file from the bin folder

~~~
> bin/start.sh
~~~


## Basic Server Configuration

* The server configuration files exist the _config_ folder. Open for edit the _difido_config.properties_ file.

~~~~~
max.execution.idle.time.in.seconds=60  -   The maximum period of time in seconds in which the server is allowed to be idle before closing the current execution.
doc.root.folder=docRoot                -    Location of the static HTML files 
path.data=data/index                   -  Location of the Elasticsearch data
~~~~~

To configure the port and host of the server

### Windows
Open for edit the **bin/start.bat** file and set the values of the **-Dserver.address** and the **-Dserver.port** properties

### Linux
Open for edit the **bin/start.sh* file, search for PORT and HOST variables and set it with your server details.

~~~~~
readonly PORT=8080

readonly HOST=0.0.0.0
~~~~~  


## Basic Client Configuration