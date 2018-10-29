Welcome to the practice-git wiki!

This Wiki stores what I learned about Git. 
## Installation
* installing Git from [here](https://git-scm.com/).
## Start
* changing the directory
```shell
cd <repo dir>
```
* initializing Git 
```shell
git init
```
* checking git status, it is always useful
```shell
git status
```
## Submitting a change
Any change in directory    &#x27F6;    Stage    &#x27F6;    Commit  
the **staged** changes means Git tracks them  
the **committed** changes means Git archives them
* Staging a change
```shell
git add <file name>
#       -A or --all #all files
```
* committing a change
```shell
git commit -m '<message>'
```
* showing previous commits
```shell
git log
```
## Seeing changes
* show difference between unstaged changes and HEAD. HEAD is the last commit by default.
```shell
git diff HEAD
```
* showing difference between staged changes and HEAD.
```shell
git diff HEAD --Staged
```
## Undo changes
* unstaging changes
```shell
git reset <filename>
```
* Fetching the last commit of the file
```shell
git checkout -- <filename>
```
## Branching
* create a branch. What Git does is cloning your current branch.
```shell
git branch <branch name>
```
* list branches
```shell
git branch
```
* jump to a branch. What Git does is fetching the branch.
```shell
git checkout <branch name>
```
* merging the branch to master
```shell
git checkout master
git merge <branch name>
```
* delete a branch
```shell
git branch -d <branch name>
```
## Remote server
remote server (usually called as Origin)  
push &#x2191;  &#x2193; pull  
local directory
* cloning an existing remote repo to your local directory
```shell
git clone <remote URL>
# it makes a directory with the repo name
```
* adding a remote server to your local directory
multiple remote can be added to a local directory
```shell
git remote add <remote name> <remote URL>
#               Origin
```
* getting info about remote
```shell
git remote [-V]
```