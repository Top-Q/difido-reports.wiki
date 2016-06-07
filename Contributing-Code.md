# Contributing Code to the Difido Project

Difido is an open source project and one of the benefit of it is that you can affect the product, add functionalities or fix bugs. 

### Find/Open issue

Almost every commit to Difido is linked to an issue. So first, browse to the [Difido issues system](https://github.com/Top-Q/difido-reports/issues) and search for the bug or feature that you want to implement. If you can't find it, look again :).
If it is really isn't there, add a new issue. Also, add the proper tag. 

### Fork the project
If you don't have permissions to push directly to the Difido repository, the best way would be would be to fork the project and create your own repository. To fork, just go to the [Difido repository](https://github.com/Top-Q/difido-reports) and click on the **Fork** button. 
Now you have your own project, so you can clone it to your local file system.
 
### Working on your own branch
First thing you will need to do is to create a branch. Name the branch issue# following the number of the issue to want to address. For example, if the issue is 202 create a branch with name issue#202

~~~~~
> git -b checkout issue#202
~~~~~

In this branch you can commit as many times as you wish. Don't worry about commit messages, they will not be ignored in later stages, so you can just use something like "wip" for each commit message.

If the implementation takes time, and you are worried about losing your local changes, you can push your branch and create a remote one

~~~~
> git push -u origin issue#202
~~~~

If you are worried about conflicts, you can rebase your branch with master. I usually do it everyday, just to make sure that the merge process will not hurt too much.

~~~~
> git checkout issue#202
> git rebase master
~~~~

You may also want to synchronize your forked repository with the original Difido repository. 

~~~~
> git checkout master
> git merge upstream/master
~~~~

More information about syncing repositories can be found on this [GitHub guide](https://help.github.com/articles/syncing-a-fork/). 

### Merging your branch
When you are done, commit everything, and test your changes. 
Now test it again J.

We like to keep the commit log of the project as clean as possible, So we should squash all our different commits that were made in the branch to a single commit using the **--squash** command. 

~~~~
> git checkout master
> git merge --squash issue#202
~~~~

Now all your changes are in the staging of the master branch. You can commit the changes and push. 

**Notice:** This time the commit message is important, so make sure to properly link it to the issue by using the issue number in the message.

~~~~
> git commit -m "An awesome new feature. issue #202"
> git push
~~~~

### Sending pull request.
Now you can send a pull request to Difido project and hopefully, you will see your changes in the coming Difido version. 
