## Git Commands – Beginner Friendly Notes

1. Git Setup & Configuration

Commands used to set your identity in Git.

Set username
git config --global user.name "dmadhuri07"

Set email
git config --global user.email "madhuridixit1201@gmail.com"

Check current configuration
git config --list

2. Initialize a Repository

Used to start Git tracking in a project folder.

Initialize git repository
git init

3. Basic Linux Commands (Used with Git)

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

4. Git Status & Tracking

Used to check file states in Git.

Check repository status
git status

5. Staging Files

Used to move files to staging area.

Add single file
git add nibba.txt

Add multiple files
git add nibba.txt nibbi.txt

Add all files
git add .

6. Unstaging Files

Used to remove files from staging without deleting.

Remove file from staging
git rm --cached nibba.txt

Restore staged file
git restore --staged nibba.txt

7. Committing Changes

Used to save changes permanently.

Commit changes
git commit -m "adding nibba nibbi"

Commit updated file
git commit -m "added changes to nibba"

8. Restoring Files

Used to undo changes.

Restore deleted file
git restore nibba.txt

Restore modified file
git restore nibbi.txt

9. Viewing History

Used to see commit history.

View commit log
git log

10. Branching

Used to create and manage branches.

Create new branch
git checkout -b dev

Switch branch
git checkout dev

Switch back to master
git checkout master

List branches
git branch

11. Working with Multiple Files

Practical file operations during Git workflow.

Create file in branch
touch nishant.txt

Add file
git add nishant.txt

Commit file
git commit -m "adding nishant"

12. Command History

Used to see all executed commands.

View command history
history
