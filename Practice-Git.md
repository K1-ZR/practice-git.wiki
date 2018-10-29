Welcome to the practice-git wiki!

This Wiki stores what I learned about Git. 
## Installation
* installing Git from [here](https://git-scm.com/).
## Start
* changing the directory
```shell
cd <repo_dir>
```
* initializing Git 
```shell
git init
```
* checking git status, it is always useful
```shell
git status
```
* getting help
```shell
git help [keyword]
#        blame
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
## Showing changes
* showing the changes happened in a commit
```shell
git show <commit_hash_string>
```
* show difference between unstaged changes and HEAD. HEAD is the last commit by default.
```shell
git diff HEAD
```
* showing difference between staged changes and HEAD.
```shell
git diff HEAD --Staged
```
* Showing who made the changes
```shell
git blame <file_name> -L<line_number>
#                     -L<start_line_number, end_line_number>
```
## Undo changes
* to unstage the changes
```shell
git reset <file_name>
```
* Fetching the last commit of the file
```shell
git checkout -- <file_name>
```
## Branching
* create a branch. What Git does is cloning your current branch.
```shell
git branch <branch_name>
```
* list branches
```shell
git branch
```
* jump to a branch. What Git does is fetching the branch.
```shell
git checkout <branch_name>
```
* merging the branch to master
```shell
git checkout master
git merge <branch_name>
```
* delete a branch
```shell
git branch -d <branch_name>
```
## Remote server
remote server (usually called as Origin)  
push &#x2191;  &#x2193; pull  
local directory
* cloning an existing remote repo to your local directory
```shell
git clone <remote_URL>
# it makes a directory with the repo name
```
* adding a remote server to your local directory
multiple remote can be added to a local directory
```shell
git remote add <remote_name> <remote_URL>
#               Origin
```
* getting info about remote
```shell
git remote [-V]
```
* pull changes to a local directory
```shell
git pull Origin master
# pull from Origin remote, master branch
```
* push changes to a remote server
```shell
git push Origin master
# push to Origin remote, master branch
```
## Tag
Its difference with the branch is that you cannot commit to a tag.
* setting a tag
```shell
git tag -a <tage_name> [commit_hash_string] -m '<message>'
# if commit hash is omitted, tag is set to the current commit 
```
* show tags
```shell
git tag
```
* show a specific tag
```shell
git show <tag_name>
```
* push a tag to remote
```shell
git push Origin <tag_name>
```
* fetching a tag
```shell
git checkout <tag_name>
```
## Bug search
* in order to find the problematic commit, follow these:
it uses bisect (binary search commit)
```shell
# start the process
git bisect start
```
```shell
# telling Git that the current commit is bad
git bisect bad
```
```shell
# telling Git the good commit
git bisect good <commit_hash_string>
```
Git suggest the next commit that needs to be checked. This process will be repeated 
until Git narrows down to the problematic commit.