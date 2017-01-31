# Server Configuration

Some of the attributes of the server can be configured via the server configuration file. The configuration settings are read only when the server launches, so any change require server restart.

#### max.execution.idle.time.in.seconds

Some frameworks does not have the ability to tell the server when execution ends. Also, in some cases, executions can crash or stopped manually. 
The *max.execution.idle.time.in.seconds* tells the server how much time to wait for any message to arrive from a single execution before the execution is marked as finished. 
Notice, that while execution is not finished, it is marked as active and it can not be deleted from the HTML view.

The default value is 600 (10 minutes)

#### days.to.keep.html.reports
HTML reports can take a lot of storage. You can set the *days.to.keep.html.reports* with the number of days you want the reports to be kept in the server. When execution is older then the number of days configured, the server will automatically delete it. It is important to notice that only the HTML reports will be deleted. The tests metadata in the Elastic will not be affected.

**Notice:** You can set execution as *locked* from the HTML view and prevent deletion.

#### custom.execution.properties


