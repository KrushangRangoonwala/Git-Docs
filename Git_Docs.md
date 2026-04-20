
```bash
git add .
git add <file name>

git commit -m "commit message"
git add 
git add .

git status
git status --stage

git commit -m "commit message"
```

three stages :
file updated --> staged --> commited



Start :

```bash
git init  # for initialize git in a folder
```

------

|File-Operation | File-State | Git-Command |
|---------------|---------------|----------------|
|file created   | untracted | `git add` for tracking |
|file updated   | Modified  | `git add` for add file-modification to Stage area|

----

```bash
git add <file_path>  : # tracking enabled for given file 
git add . -> # for all files of folder  
# Tracking  _means now git handle what lines of code added or removed from 
# its last Stage_operation
# it means changes after last Stage_operation are tracked 

git diff <file_path>: # show difference which lines of code added or removed 
# for given file from its last Stage_operation ("git add" -operation)
# it means changes after last Stage_operation are shown

git rm <file_path> : # Unstage the file, file status: Untracked  

git status : # For showing which files are 
# (a) modified & staged 
# (b) modified & not staged   
# (c) staged files  

# file status flow : 
# (i) file locally modified & not staged (ii) file staged (iii) file committed*/
```


```bash
git commit -m "commit message" :
# finally code committed >> commit contains 4 things :
# (1) Commit ID (2) author name & email (3) date & time (4) commit message 

git commit -a -m "commit message" :
# for stage and commit at same time 

git log : # show all commits with above 4 things
git log --oneline : # show all commits with its short ID and commit message
git show <short_commit_ID> : # shows changes made in that commit
git blame <filePath>: # separately shows
# (1)commit id (2)author (3)date & time **FOR **each lines of that file

# We should **not **commit whole code in one single commit ,bcs it makes difficult 
# for us to figure out changes between sequential two commits We should work on 
# single functionality & than do commit, it make easier to figure out changes 
```

```bash
git reset --hard <commit_id>
# whichever commit_id specified , head of commit's linked list(history) will go to that commit_id ,
# It means All the next commits after that commit-id, will be removed, 
#  Now, we cannot go to that commits,it was deleted
```

```bash
git revert <commit_id>
# All the changes done in that commit id will be reverted, means 
# which things were added will be removed & 
# things were removed will added
# now we can stage that code and make new commit on it
```
```bash
git remote -v # for listing remote repositery links 
git remote add <server-name> <repositery link> 
# Ex: 
git remote add origin "git@github.com:KrushangRangoonwala/repositary-name"

git remote remove origin # to remove remote from pc 
```
```bash
git push # for pushing code on repositery 
# this will push current branch on github 
```
```bash
# Ex. 
git branch 
# output: 
branch-1
branch-2
main

git checkout "branch-1"  # move to "branch-1" 
git push # this will push only "branch-1" on github

git push origin "branch-2" # when current branch is different and 
# and you want to push different branch on github

# If push for 1st time 
git push -u origin main
```


## Setting up SSH key
[﻿Checking for existing SSH keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys#checking-for-existing-ssh-keys) in pc

` ls -al ~/.ssh` 

_ex , output : _`_id_ed25519.pub_` 

[﻿Generating a new SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key) 

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```
[﻿Adding a new SSH key to your github account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account#adding-a-new-ssh-key-to-your-account) 

```bash
clip < ~/.ssh/id_ed25519.pub
```
![image.png](https://eraser.imgix.net/workspaces/jh5yGTm0JIeEPpIVti1M/OBXnAbyTRlZrdpMPrDTMSm5jBI93/RJHfKSPxV093b32VMcj7w.png?ixlib=js-3.7.0 "image.png")



![image.png](https://eraser.imgix.net/workspaces/jh5yGTm0JIeEPpIVti1M/OBXnAbyTRlZrdpMPrDTMSm5jBI93/cQAkeeWD5qF3GQ_0apF-a.png?ixlib=js-3.7.0 "image.png")

```bash
git brach # show current branch & other all branch
git branch "new-branch-name" # create new branch
git checkout "new-branch-name" # branch becomes current branch 
git checkout -b "new-branch-name" # creat new branch & become current branch
# For updating branches on gitHub ,we have to push it,too

git branch -M "rename_branch" # to rename current branch
```
-------- 

### Merging of Branch :

**using CLI** : 

```bash
git merge origin/"other-branch-name" 
# currently we are in whichever branch, "other-branch-name" branch on "origin"-server will be merged into our current branch
```

**using github** : 

for bring merged file in our local , git

