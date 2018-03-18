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

## Customizing the mail

### Changing the Mail Subject

You can change the mail subject to better suite your needs. The template file *mail_subject.vm* is kept in the *configuration* folder.
The template is written with the [Velocity](http://velocity.apache.org/engine/1.7/user-guide.html#velocity-template-language-vtl-an-introduction) template language, so you can easily add different conditions that will affect the text of the subject.
Metadata object that describes the execution that was just ended is injected to the template. For more information on the date that is available in the object please refer to the [Execution Metadata Object](https://github.com/Top-Q/difido-reports/wiki/Sending-Mails#execution-metadata-object) section

For example, a template that will change the text of the subject according to the number of failed tests would look something like this:

``` Velocity
#if ($meta.numOfFailedTests > 0)
	Execution $meta.id has finished with $meta.numOfFailedTests failures out of $meta.numOfTests tests 
#elseif ($meta.numOfTestsWithWarnings > 0)
	Execution $meta.id has finished with $meta.numOfTestsWithWarnings warnings out of $meta.numOfTests tests 
#else
	Execution $meta.id has finished with $meta.numOfTests successful tests 
#end

```

### Changing the Mail Body

You can also change the template of the mail body. The template file *mail_body.vm* is kept in the *configuration* folder.
The template is written with the [Velocity](http://velocity.apache.org/engine/1.7/user-guide.html#velocity-template-language-vtl-an-introduction) template language, so you can use all the power of it for creating more interesting messages.
Metadata object that describes the execution that was just ended is injected to the template. For more information on the date that is available in the object please refer to the [Execution Metadata Object](https://github.com/Top-Q/difido-reports/wiki/Sending-Mails#execution-metadata-object) section


### Execution Metadata Object

Both mail and subject templates are injected with the $meta object. The object can be used to retrieve and display data or to use in conditions. The attributes that are existed in the object are:

````
id : Decimal - The id of the execution
description : String - The description of the execution as described by the user
comment : String - A comment for the execution
properties : Map - Free list of properties that can be specified by the user
duration : Decimal - The duration of the execution 
folderName : String - The name of the folder in the file system that holds the report file. E.G. execution_2015_04_14__22_15_38_84
uri : String - he uri of the index file of the execution report. E.G. reports/execution_2015_04_14__22_15_38_84/index.html
date : String - The date in which the execution was created in. E.G 16/10/2016
time : String - The time in which the execution was created in. E.G 12:32:11:23
active : Boolean - Is the execution is currently active or is it already finished
lastAccessedTime : Decimal - The last time in absolute nanoseconds that this execution was changed
numOfTests : Decimal - Overall number of tests in the execution
numOfSuccessfulTests : Decimal - Number of successful tests in the execution
numOfFailedTests : Decimal - Number of failed tests in the execution
numOfTestsWithWarnings : Decimal - Number of tests with warnings in the execution
numOfMachines : Decimal - Number of machines that were reported to this execution
timestamp : String - The date and time in which the execution has started in. E.G. 2015/05/12 18:17:49


````
