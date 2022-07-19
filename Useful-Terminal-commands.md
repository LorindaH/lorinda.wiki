Here are some commands I use. As well as using them in my Mac's Terminal app, you can access the Terminal in apps like VSCode or Termius.

Navigate:
* Go to a directory/folder (replace "folder" with your folder name): `cd folder`
* Go up to the parent folder: `cd ../`
* List files and directories without additional options: `ls`
* List files and directories with additional information like date of creation: `ls -l`
* List files and directories with hidden files: `ls -a`
* List files and directories with additional information and hidden files: `ls -la` or `ls -al`

Git commands:
* Stash uncommitted changes on the server: `git stash`
* Pull/update the branch assigned to the site in the Git configuration file: `git pull`
* Tell Git to only update your branch if it can be fast-forwarded without creating new commits: `git pull --ff-only`
* See what branch you are currently on: `git status`
* Move to a different branch (replace "branch" with your branch name): `git checkout branch`
