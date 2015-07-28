# Difido Server API Documentation

Root URL: http://<server>:<port>/api/

## Execution Resource

### Add execution
Adding new execution in the server

**Request**

URI: executions/.

Method: POST

Content Type: application/json

Body:
````
{
   "description":"<User description>",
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

