# Sending mails from the Difido server

The Difido server now supports sending mails at the end of the execution. The mail can contain different attributes of the execution like the overall, failed and warning tests in the execution, the number of machines that were reported to it and a link to the HTML report.


## Configuring SMTP details

To enable it, you will need to enable sending mails and to specify your organization SMTP details in the *difido_config.properties* configuration file

For example:

~~~~
enable.mail=true
mail.ssl=true
mail.to.address=destination@mycompany.com
mail.from.address=source@mycompany.com
mail.smtp.host=smtphost
mail.smtp.port=25
mail.user.name=myusername
mail.password=mysecretpassword
mail.cc.address=otherdestination@mycompany.com
~~~~

If you want to send mail from a Gmail address, you configuration should look something like this:

~~~~
enable.mail=true
mail.ssl=true
mail.to.address=destination@gmail.com
mail.from.address=source@gmail.com
mail.smtp.host=smtp.gmail.com
mail.smtp.port=587
mail.user.name=myusername@gmail.com
mail.password=mysecretpassword
mail.cc.address=otherdestination@gmail.com
~~~~

**IMPORTANT:** You will probably also need to change your Gmail settings and to [allow access for less secure apps](https://www.google.com/settings/security/lesssecureapps).

## Changing the mail body

You can also change the template of the mail body. The template file *mail.vm* is kept in the *configuration* folder.
The server is using [Velocity](http://velocity.apache.org/engine/1.7/user-guide.html#velocity-template-language-vtl-an-introduction) as the template language, so you can use all the power of it for creating more interesting messages.
The main object that you can use in your template is called $meta, and it has the following members:

~~~~java

		/**
		 * The id of the execution
		 */
		private int id;

		/**
		 * The name of the folder in the file system that holds the report file.<br>
		 * e.g. execution_2015_04_14__22_15_38_84 <br>
		 */
		private String folderName;

		/**
		 * The uri of the index file of the execution report. <br>
		 * e.g. reports/execution_2015_04_14__22_15_38_84/index.html
		 */
		private String uri;

		/**
		 * The date in which the execution was created in. <br>
		 * e.g. 16/10/2016
		 */
		private String date;

		/**
		 * The time in which the execution was created in. <br>
		 * 12:32:11:23
		 */
		private String time;

		/**
		 * Is the execution is currently active or is it already finished
		 */
		private boolean active;

		/**
		 * The last time in absolute nanoseconds that this execution was
		 * changed. This is used for calculating if the max idle time is over
		 */
		private long lastAccessedTime;

		/**
		 * Overall number of tests in the execution
		 */
		private int numOfTests;

		/**
		 * Number of successful tests in the execution
		 */
		private int numOfSuccessfulTests;

		/**
		 * Number of failed tests in the execution
		 */
		private int numOfFailedTests;

		/**
		 * Number of tests with warnings in the execution
		 */
		private int numOfTestsWithWarnings;

		/**
		 * Number of machines that were reported to this execution
		 */
		private int numOfMachines;

		/**
		 * The date and time in which the execution has started in. e.g.
		 * 2015/05/12 18:17:49
		 */
		private String timestamp;

~~~~

### End execution before timeout 

In order to mark execution active=false immediately, not waiting for the server's timeout, you may trigger 2 rest calls as it is described in this guide API section. 

A quick shell curl command can be sent to achieve that, (replace the relevant $PARAMS):

    curl -X PUT http://reportserver:8585/api/executions/$(curl -H "Content-Type: application/json" -X POST -d '{"description":"$REPORT_DESCRIPTION","executionProperties":{"build":"$BUILD_NUMBER","user":"Jenkins","version":"$VERSION"},"shared":true,"forceNew":false}' http://reportserver:8585/api/executions/)/?active=false 