Welcome to the practice-git wiki!

This Wiki stores what I learned about Git. 
## Installation
* installing Git from [here](https://git-scm.com/).
## Start
* changing the directory
```shell
cd [repo dir]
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
git add [file name]
        -A #all files
        --all #all files
```
* committing a change
```shell
git commit -m '[message]'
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
* show difference between staged changes and HEAD.
```shell
git diff HEAD --Staged
```
## Undo changes
* 