# H2 Server

Since version 3.0.00 the Difido server is longer using the *docRoot/reports/meta.json* to keep all the execution records. In order to achieve better performance and to keep the memory foot print smaller, the Difido is now using an embedded H2 server. The server data is kept in single files located in *docRoot/reports/* with the default name *database.mv.db*. 

In some cases you may want to view the data or even edit it. Doing so is very easy with H2 since it is also includes an embedded client. To open the client, navigate to *http://[host]:[port]/h2-console*. In the login screen, submit the following settings:

```
JDBC URL: jdbc:h2:./docRoot/reports/database
User Name: sa
Password: 
```
After successful login, you will see three tables: *EXECUTION_METADATA*, *EXECUTION_PROPERTIES* and *EXECUTION_STATE*
