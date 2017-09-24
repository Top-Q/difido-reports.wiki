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
	<repositories>
		<repository>
			<id>topq</id>
			<url>http://maven.top-q.co.il/content/groups/public</url>
		</repository>
	</repositories>
.
.
.
.
.
	<dependency>
		<groupId>il.co.topq.report</groupId>
		<artifactId>difido-server</artifactId>
		<version>2.2.00</version>
                <scope>provided</scope>
	</dependency>
~~~~

Example POM:

```XML
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>my.company</groupId>
	<artifactId>awesome-mail-plugin</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<difido.version>2.2.00</difido.version>
		<maven.compiler.source>1.8</maven.compiler.source>
		<maven.compiler.target>1.8</maven.compiler.target>
	</properties>

	<repositories>
		<repository>
			<id>topq</id>
			<url>http://maven.top-q.co.il/content/groups/public</url>
		</repository>
	</repositories>
	<dependencies>
		<dependency>
			<groupId>il.co.topq.report</groupId>
			<artifactId>difido-server</artifactId>
			<version>${difido.version}</version>
			<scope>provided</scope>
		</dependency>
	</dependencies>

</project>

```

### Plugin Implementation
Currently there is only a single plugin interface, the **ExecutionPlugin** interface. Implementing this interface will allow you to receive event at the end of each execution and when triggered manually from the web interface.

~~~~ Java
public class MyAwesomePlugin implements ExecutionPlugin {

	public String getName() {
		return "MyAwesomePlugin";
	}

	public void onExecutionEnded(ExecutionMetadata metadata) {
		//TODO: Do something cool with it.
	}
        
	public void execute(List<ExecutionMetadata> metadataList, String params);
		//TODO: Do something cool with it.
	}



}
~~~~

### Adding the Plugin

When the plugin is ready, pack it to a jar and copy it to the server **plugin** folder.
Shutdown the server and add your plugin class full name to the **plugin.classes** property in the **config/difido_config.properties**. For example:

~~~~ Properties
plugin.classes=my.plugin.package.MyAwesomePlugin 
~~~~

## Mail Plugin
The Difido server is using the plugin mechanism for sending mails at the end of the execution. Understanding the mechanism allows you to easily change the content of the emails that are sent. 
To to that, all you need to do is to extend the **DefaultMailPlugin** and override the appropriate *protected* methods, and add your plugin to the server as explained in the previous sections.

~~~~ Java
public class MyMailPlugin extends DefaultMailPlugin {

	public String getName() {
		return "MyMailPlugin";
	}

	@Override
	public String getMailSubject() {
		return "My customed mail subject";
	}

}

~~~~

For example, let's say that you want to read the mail recipients list from the execution properties instead from the server configuration file. 

```Java
/**
 * Mail plugin that allows setting the mail recipients list from the client
 *
 */
public class DynamicRecipientsMailPlugin extends DefaultMailPlugin {

	/**
	 * In case the 'to' was defined as one of the execution properties, it will be
	 * used as the mail addresses recipients. If not, it will roll back to the
	 * addresses defined in the server configuration file. <br>
	 * To use the plugin, add execution properties with name 'To' and comma
	 * separated list of mail recipients. <br>
	 * <br>
	 * For example:<br>
	 * execution.properties=To=coluyo@zipcad.com,lewoj@taphear.com <br>
	 * 
	 */
	@Override
	protected String getToAddress() {		
                final String to = getMetadata().getProperties().get("To");
		if (StringUtils.isEmpty(to)) {
			return Configuration.INSTANCE.readString(ConfigProps.MAIL_TO_ADDRESS);
		}
		return to.replace(',', ';');
	}

	/**
	 * The name of the plugin. Mostly for logging.
	 */
	@Override
	public String getName() {
		return "DynamicRecipientsMailPlugin";
	}

}

```

## Plugin Lifecycle
Remember that at every event a new instance of your plugin is created and destroyed immediately after. If you want to save any state you will need to save it externally, e.g. file.

