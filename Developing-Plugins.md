# Developing Plugins

The Difido server can be extended using plugins. Plugins can add behaviour to the server with different hooks. A common example is to change the of the email that is sent at the end of the execution or even enrich it with additional data.

To create your own plugin, all you need to do is:
* Create a new Java project. It can be Maven, Gradle or just a simple Java project and add the Difido server artifact as a dependency
* Implement one of the plugin interfaces
* Build your project to jar
* Copy the jar to the server plugin folder
* Edit the server configuration file and add the name of your plugin class

We will cover all of the steps in detail in the following document.

_Note:_ The plugin mechanism was added in version 2.0.03

### Create a new Java project
You can create the project with any Java build tool or even create it as simple Java project. 

**Maven**

After creating your project, add the Difido server artifact as a dependency in your POM file

~~~~ XML
	<dependency>
		<groupId>il.co.topq.report</groupId>
		<artifactId>difido-server</artifactId>
		<version>2.0.03-SNAPSHOT</version>
	</dependency>
~~~~

### Implement Plugin Interface
Currently there is only a single plugin interface, the 'ExecutionPlugin' interface. Implementing this interface will allow you to receive event at the end of each execution.

## Plugin Lifecycle
Remember that at every event a new instance of your plugin is created and destroyed immediately after. If you want to save any state you will need to save it externally, e.g. file.
