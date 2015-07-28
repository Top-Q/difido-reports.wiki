# Execution Properties

You have the ability to add more information on each execution, like description and properties. The information is then shown in the *Execution List*. The description will be shown instead of the link to the execution HTML reports and the properties will be show as additional columns in the table. 
If you want to avoid stressing the table and limit the type of properties you can configure the allowed properties in the server configuration file as described later on.

## Adding Properties from the API
In the create new execution api, you can pass *Execution Details* json. In the json you can add *description* field from type string and a list of key value pairs (map), that describes the execution properties. 
More information can be found on the API page (TBD)

## Adding properties from JSystem
Difido can work with various frameworks, but a good usage example is the integration with the JSystem framework. 
To configure the execution description and properties from JSystem, simply edit the *remoteDifido.properties* file that is created in the root of the runner.
In the file you can add values to the following fields:

````
execution.description=Deposit Center Tests
execution.properties=user=Itai;env=qa03;version=6.32.0123
````

The *execution.description* desc


