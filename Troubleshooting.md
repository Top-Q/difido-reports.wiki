# Troubleshooting

## Q: It takes too much time for the server to launch

If you encounter slow server startup on linux environment, it may be caused due to the method linux uses to generate random keys, more information can be found [here](https://confluence.atlassian.com/crowdkb/crowd-startup-takes-an-extremely-long-time-on-linux-762872528.html).

**To fix this, follow these steps:**

1. Open the $JAVA_HOME/jre/lib/security/java.security file in a text editor.
2. Find the line: securerandom.source=file:/dev/random .
3. Change it to read: securerandom.source=file:/dev/urandom.
4. restart the server.

## Q: I need to refresh the HTML reports a few times before I see the data.

You may use a VM or an NFS with slow IO. To prove that is it the case, download the [this jar](res/test.jar) file, copy it to the Difido folder and launch it by running:

````
java -jar test.jar
````

If any of the calls takes longer then 50 ms, then you have a slow IO storage.