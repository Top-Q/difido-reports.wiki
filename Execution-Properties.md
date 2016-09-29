# Execution Properties

You have the ability to add more information on each execution, like execution description and custom properties. 

The information is then shown in the *Execution List*. The description will be shown instead of the link to the execution HTML reports and the properties will be shown as additional columns in the table. 

If you want to avoid stressing the table and limit the type of properties you can configure the allowed properties in the server configuration file as described later on.

## Adding Properties from the API
In the create new execution api, you can pass *Execution Details* json. In the json you can add *description* field from type string and a list of key value pairs (map), that describes the execution properties. 

More information can be found on the [[API Page|Server-API]].

### Adding properties from JSystem
Difido can work with various frameworks, but a good usage example is the integration with the JSystem framework. 
To configure the execution description and properties from JSystem, simply edit the *remoteDifido.properties* file that is created in the root of the runner.

In the file you can add values to the following fields:

````
execution.description=Deposit Center Tests
execution.properties=user=Itai;env=qa03;version=6.32.0123
````

In the *execution.description* field, you can add the description of the execution and in the *execution.properties* you can add a semicolon separated list of key values. 
Notice that this file is read only when the JSystem is launched, so you will need to restart the runner in order for any changes to take affect.

## Filtering properties
Since every execution property is added as a new column to the execution list table, You may not want to permit every user to add any execution property.

To filter the properties, shutdown the server, open for edit the configuration file (difido_config.properties), and locate the *custom.execution.properties* field.
You can now add the allowed properties as semicolon separated list of values

````
custom.execution.properties=user;env;version
````

After relaunching the server, only properties with the specified keys will be added to the executions. 

**Notice:** if the list is empty or if the field does not exist in the configuration file, all properties will be allowed. 

# Main Table header customization
Add "execution.table.headers" property under the config directory in the **difido_config.properties**
``````
<Difido_Home>/config/difido_config.properties
``````
**example**
``````
execution.table.headers=Scenario;Branch;targetVersion;SetupName;Date;Time;# Tests;# Successful;# Warnings;# Failed;Active
``````
**Note:**
There is not need to add the *id* and *description* headers. Those headers will always be added to the table.




