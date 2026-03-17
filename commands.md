## ⚙️ Git Setup & Configuration



Commands used to set your identity in Git.

Set username
git config --global user.name "dmadhuri07"

Set email
git config --global user.email "madhuridixit1201@gmail.com
"

Check current configuration
git config --list


## 📁 Initialize a Repository

Used to start Git tracking in a project folder.

Initialize Git repository
git init



## 🖥️ Basic Linux Commands (Used with Git)

Helpful commands to manage files and folders.

List files
ls

Clear terminal
clear

Show current directory
pwd

Create files
touch nibba.txt nibbi.txt

Delete file
rm nibba.txt

Change directory
cd git-for-devops



## 📌 Git Status & Tracking

Used to check the current state of files.

Check repository status
git status



## ➕ Staging Files

Used to move files to the staging area.

Add a single file
git add nibba.txt

Add multiple files
git add nibba.txt nibbi.txt

Add all files
git add .



## ➖ Unstaging Files

Used to remove files from staging without deleting them.

Remove file from staging
git rm --cached nibba.txt

Restore staged file
git restore --staged nibba.txt



## 💾 Committing Changes

Used to save changes permanently in Git.

Commit changes
git commit -m "adding nibba nibbi"

Commit updated file
git commit -m "added changes to nibba"



## ♻️ Restoring Files

Used to undo file changes.

Restore deleted file
git restore nibba.txt

Restore modified file
git restore nibbi.txt



## 🕒 Viewing History

Used to see commit history.

View commit log
git log



## 🌿 Branching

Used to create and manage branches.

Create a new branch
git checkout -b dev

Switch branch
git checkout dev

Switch back to master branch
git checkout master

List all branches
git branch



## 📂 Working with Multiple Files

Practical file operations during Git workflow.

Create file in branch
touch nishant.txt

Add file
git add nishant.txt

Commit file
git commit -m "adding nishant"



## 📜 Command History

Used to see all previously executed commands.

View command history
history


## Check Changes
git diff
git diff --staged


## Undo
git reset --soft HEAD~1
git reset --hard HEAD~1
git restore file.txt


## Branching
git branch
git branch dev
git checkout dev
git checkout -b feature
git checkout master


## Merge
git merge dev

## Remote (GitHub)
git remote add origin https://github.com/username/repo.git
git remote -v


## Push
git push origin master
git push -u origin master


## Pull
git pull origin master


## Clone
git clone https://github.com/username/repo.git


## Stash
git stash
git stash apply
git stash list


## Tag
git tag v1.0
git push origin v1.0