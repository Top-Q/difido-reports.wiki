#Difido Packaging Instructions
##Checking Resource Files
**Line endings** - In some cases, the line ending of some of the files may change in your local machine. This is especially important in the Linux bash scripts that may change to line ending from type LF to CRLF. One way to check it is by using some kind of an editor like notepad++ to check the lined endings. Another way is just to clone again the project (It is in the correct format in the Git repository).
Take a look at the .gitattribute file to get a full list of the files that have to have the LF end of line. 

**Sanpshot versions** - From obvious reasons, It is extremely important not to release the project with snapshot dependencies. Before starting the release process, go over the modules and make sure that there are no dependencies that have a version with suffix SANPSHOT.

##Set version to release
Go over all the POM files and set all the versions of the artifacts and the dependencies to the release versions


##Create Annotated Git Tag
To create a tag for the version, open your operating system console or the Git Bash, cd to the Difido folder and type the following command:
```
> git tag -a <version> -m "<Your comment>"
```

##Push Changes to the Remote Repository
To push all the changes, including the new tag that we have just created, execute the following commands from the console:

```
> git push
> git push origin <new tag name>
```

If you don’t have any other tags in your workspace you can push the master branch and the tag in one command:
```
> git push origin --tags
```


##Deploy Artifacts

First make sure that your Maven settings.xml is updated with the Nexus user credentials:

````xml
<server>
	<id>topq</id>
	<username>*********</username>
	<password>*********</password>
</server>
````
Open the console and browse to the _jsystem-parent_ folder. Execute the following command
````
> mvn clean deploy 
````

##Set Snapshot Version
Set the version in run configuration you created in the first section to a snapshot of a forwarded version :

Make sure that the version was updated in all the poms and commit the changes.


##Push Changes to the Remote Repository
Push the new version to the remote git repository
```
> git push
```

##Updating the release notes
Go over all the issues that are linked to the release and add them to the release notes.

##Updating the GitHub release
Create a new release in the GitHub site and upload the binaries