# Running Locally with TestNG

Difido can use with the TestNG framework to create flexible reports that can be viewed at run-time.

An example for existing TestNG project that make use of the Difido reports can be found [here](https://github.com/Top-Q/difido-reports/tree/master/examples/testng-example)

## Adding the Difido to the project

### Maven

Since Difido is not yet available in the central Maven repositories, you will need to add JSystem as a repository in your project POM file
~~~~ xml
<repositories>
	<repository>
		<id>topq</id>
		<url>http://maven.top-q.co.il/content/groups/public</url>
	</repository>
</repositories>
~~~~~

The Difido project

~~~~~ XML
<dependency>
	<groupId>il.co.topq.difido</groupId>
	<artifactId>difido-testng</artifactId>
	<version>LATEST</version>
</dependency>
~~~~~


## Adding the Difido as listener
You can register the Difido in any standard TestNG registration method. The recommended way is to use *@Listeners* annotation


~~~~~ Java
@Listeners(il.co.topq.difido.ReportManagerHook.class)
public abstract class AbstractTestCase {
	
	protected ReportDispatcher report = ReportManager.getInstance();

}

~~~~~
After registration, the report dispatcher object is available for your use.

## Usage Example
All of the report functionality is exposed via the `ReportDispatcher` that was instantiated in the above code snippet.

Here are some usage examples:

```Java
		report.log("Simple log message");
		report.log("Message with toggle", "The toggle body");
		report.log("Message that fails the test", Status.failure);
		report.logHtml("Html message", "<b>Will appear in bold</b>", Status.success);
		report.addTestProperty("User", "Itai");
		report.addRunProperty("Build", "1.0.12");
		report.addImage(new File("screenshot.png"), "My screenshot");
		report.addImage(new File("system.log"), "System log file");
		report.startLevel("Messages will be hidden in this level");
		report.log("Message 1 in toggle");
		report.log("Message 2 in toggle");
		report.log("Message 3 in toggle");
		report.endLevel();
```

For more examples, please refer to the [TestNG example project](https://github.com/Top-Q/difido-reports/tree/master/examples/testng-example)

## Output
When running from an IDE the reports are generated in *<project root>/test-output/difido/current*. When running directly from Maven the reports a generated in the *target/difido/current* folder
