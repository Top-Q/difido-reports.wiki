# Remote Difido Properties Explained

Connecting JSystem with the Difido server can be a powerful solution that can help teams share and organize the various execution results. 

However, there are many options to integrate the systems and setting them can be a bit confusing, especially all the properties that are related to the shared executions.

In this page, I will try to shed some light on the subject. 

## use.shared.execution

First, there are two kinds of executions, shared and not shared. Shared executions can be, as the name suggests, shared between a number of machines. 

When execution is set to shared, you, and everyone else that are using the server can add additional reports to it as long as it is set to active. The execution will be active until the idle timeout that is configured in the server is reached or until it is set to not active using the server API call. When execution is no longer active, it can no longer set to active. 

If you want your execution to be shared, or if you want to append results to a single execution, set the *use.shared.execution* to *true*. 

If the *use.shared.execution* is set to *false*, it will include only a single run and will be closed when the run is finished. No more executions can be appended to it.

## force.new.execution
If you set your execution to be shared, your reports can be appended to any other execution that is shared in the system and it is still active, but, in some cases, you want to create a shared execution but you want to make sure that this is a new execution. 

In this case, configure the *force.new.execution* to true.

