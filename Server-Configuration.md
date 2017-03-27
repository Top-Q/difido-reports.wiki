# Server Configuration

Some of the attributes of the server can be configured via the server configuration file. The configuration settings are read only when the server launches, so any change require server restart.
The configuration file is located in **<server root>/cfg/difido_config.properties**

#### max.execution.idle.time.in.seconds

Some frameworks does not have the ability to tell the server when execution ends. Also, in some cases, executions can crash or stopped manually. 
The *max.execution.idle.time.in.seconds* tells the server how much time to wait for any message to arrive from a single execution before the execution is marked as finished. 
Notice, that while execution is not finished, it is marked as active and it can not be deleted from the HTML view.

The default value is 600 (10 minutes)

#### days.to.keep.html.reports
HTML reports can take a lot of storage. You can set the *days.to.keep.html.reports* with the number of days you want the reports to be kept in the server. When execution is older then the number of days configured, the server will automatically delete it. It is important to notice that only the HTML reports will be deleted. The tests metadata in the Elastic will not be affected.

**Notice:** You can set execution as *locked* from the HTML view and prevent deletion.

#### custom.execution.properties
Binders can send to the server execution properties (sometimes called run properties). The properties are added to the HTML report but they are also displayed as columns in the server execution table. 
You may want to filter the properties and not allow any user to add properties that will make the execution table too long. In this property, you can specify which properties the server should accept. 
If none were set, the server will display all the properties.

#### execution.table.headers
Another way to control the execution table is to specify the exact columns that you wish to see in the table. The order on which you specify the columns, is also the order that used for displaying the table.

#### plugin.classes
You can implement and add plugins to the server. More information on the plugins can be found in the [[developing plugins|Developing-Plugins]] section.

#### external.links
You can use the Difido server as a portal for all of your automation peripheral systems. For example, Jenkins or your Wiki.
In the *external.links* property you can set a list of addresses and names of the system. This links will be added to the navigation bar of the Difido web view.

For example:

```
external.links=Jenkins=http://192.168.12.230;Wiki=http://192.168.12.145
```


