# Git workflow 
The workflow is based of [this branching](http://nvie.com/posts/a-successful-git-branching-model/) model.

## Git philosophy
### The master branch
This branch will only contain a **working** version of the development branch at the end of every sprint.
The master branch will only be controlled by the leads. The reason for this is to always have a version of the project that is deliverable to a customer, and is guaranteed to work to an extent.

### The development branch
Whenever a feature is finished, it will be merged into the development branch by a selected reviewer. This makes the development branch the bleeding edge version of the master.

### Feature branches
Every new feature will be developed on its own feature branch. This branch will be forked from the development branch and initiated the moment that work on a new feature is started. All feature branches will follow the same naming guidelines. These names must be in the form ```feature-{name of trello card}```.

### Commits
Committing is an important feature of Git. It is wise to commit often when part of the feature is working. 
Commits require a commit message. It is mandatory to write a detailed commit message describing what has been done in a commit. That way it will be easy to see what has been done at what point in time.

### Merging
When a feature is in development the development branch is bound to update before the feature is ready.
This will likely cause a merge conflict. This conflict needs to be resolved before a pull-request is made.
Whenever a feature is ready the development branch needs to be fetched again into the feature branch to resolve these conflicts. After resolving said conflicts, make sure to merge development into your feature branch again to make sure you are indeed working with the latest version of development.

### Pull requests
When a feature is fully finished and there are no more merge conflicts left, a pull request can be made.
This is easy to do from the GitHub website. Be sure to check the version of the development branch hasn't been increased while resolving merge conflicts. While making a pull-request be sure to add a small description of the work that has been done, as to make it easier for the reviewers to review the important changes.

### Tools
The usage of the GitHub GUI will be forbidden as it disables people to follow this philosophy by doing for to much work in the background.

## Git workflow cheat-sheet
Here is a cheat-sheet that contains copy-pastable commands which enables use of this git workflow.

### Starting work on a new feature
`git checkout -b feature-* development`
(Change * to a short name of the feature that will be developed in the branch)

### Commiting
Add files to commit:
`git add path/to/file.cpp` 

**Don't** use:
`git add .` or `git add -a`
This could add unwanted files such as build files, or even worse, for example private keys to a server.

Making a commit:
`git commit -m "Commit Message"`

### Force push
The usage of the force push command is banned.

### Resolving merge conflicts
Pulling the development branch:
`git merge --no-ff development`
This will list all the conflicts, so it will be easy to find and resolve the conflicts that have appeared.

### Before submitting a pull-request
Check this list before submitting a pull-request:
* Is my feature finished?
* Does my feature work according to the list of requirements?
* Have I fetched a copy of the most recent development version? 
* Have I resolved all merge conflicts?

After this it is easy to make a pull-request on the GitHub website, but make sure to specify that the pull-request is from the feature branch to the development branch and **not** to the master branch (this is what GitHub defaults to).

## Step-by-step guides

### Engineers

All engineers will need to adhere to this git workflow when developing features for their respective modules. First off, starting work on a new feature:

1.	git checkout development
2.	git pull
3.	git checkout -b feature-FEATURENAME

Now work can be done on the new feature. Committing this work is done as following:

4.	git add path/to/file.cpp
5.	git commit -m “Commit message”
6.	git push
When the feature is done and quality up to par it is time to merge into the development branch.
7.	git fetch
8.	git merge origin/development

Repeat above process until feature is complete and satisfies the set code quality standards.
Now it’s time to create a pull request on Github. Describe the feature accurately in the body and another engineer review the pull request before merging the feature. If anything seems awry, contact your scrum-master or a lead for review! If everything is as it should be, it is time to delete the feature branch.

9.	Git branch -d feature-FEATURENAME; git push origin :feature-FEATURENAME

### Leads

TBD