# Getting Started

## Elasticsearch Installation

While using Elasticsearch with Difido is not mandatory, this is highly recommended since it will allow better understanding of the test execution history. 

**Note:** From version 5.x Elasticseach does not support embedding the server in other applications. As a result, from Difido 2.1.xx, users need to install the Elasticsearch separately. 

To install Elasticsearch, [download](https://www.elastic.co/downloads/elasticsearch) the latest version from Elasticseach site and follow the installation instructions for your platform of choice.

If you install the Elasticseach in the same machine as the Difido server, no further steps are required, otherwise, refer to the [[server configuration section|Server-Configuration]] for information on how to configure the Elastic host and port. 

## Difido Server Installation

Launching the server is designed to be as simple as possible. Make sure you have Java 8 installed, [[download | https://github.com/Top-Q/difido-reports/releases]] the server, extract it and run the appropriate launching script from the bin folder according to your operating system.

You may want to set the server **host** and **port**. You will find those properties on the launching scripts.

### Linux/Mac
~~~
> bin/start.sh
~~~

If you are connecting to the machine via SSH and you don't want the server to close when you end the SSH session, you can use the **nohup** command.

~~~
> nohup bin/start.sh &
~~~

You can also install the server as a service by following the instructions in the [[running as Linux service|Running-as-Linux-Service]] section.

### Windows
~~~
> bin/start.bat
~~~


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


### Client Configuration
To configure the client, look at the wiki pages of your selected binder and at the [[client configuration|Client-Configuration]] section.