# Difido Server API Documentation

Root URL: http://<server>:<port>/api/

## Execution Resource

### Add execution
Adding new execution in the server or joining to an existing shared execution

**Request**

URI: executions/

Method: POST

Content Type: application/json

Body:
````
{
   "description":"<Execution description>",
   "executionProperties":{
      "key0":"val0",
      "key1":"val2"
   },
   "shared":false,
   "forceNew":false
}
````
**Response**

The call will return the execution id
Body:

```
5
```

### End Execution
Setting execution to not active. This will not allow any reports to be added to the executions. This is an irreversible process that 

URI: executions/<execution id>?active=false

Method: PUT

Content Type: text/plain

## Machine Resource
After having the execution id, user should add his own machine to the execution.

### Add Machine

**Request**

URI: executions/<execution id>/machines

Method: POST

Content Type: application/json

Body:
````
{
   "type":"machine",
   "name":"<Machine name>",
   "status":"success",
   "children":null
}
````
**Response**

The call will return the execution id
Body:

```
5
```