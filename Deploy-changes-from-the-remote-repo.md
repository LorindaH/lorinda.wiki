When you’re ready to publish your changes to the site, you deploy them from your remote repository (repo) to your live site (on the remote/hosting server). We usually deploy changes from the project's GitHub repo.

## Merge your branch

Before you start, merge the branch you’re working on with the live site’s branch. The live branch will likely be called 'staging' for the staging site and 'master' or 'main' for the live site. You can merge the branch in the GitHub Desktop app or create a pull request in GitHub. 

## Backup the database

It’s also a good idea to download a backup of the live database (in case something goes wrong and you need to roll back the changes).

## Deploy a GitHub repo

To deploy to a site from a GitHub repo:

1. Open the Termius app and connect to the server using an SSH connection. 
2. Run the following to see the files in the directory: `ls -al`
3. Go to the right directory, i.e. for the staging site, run: `cd staging`
4. Run the following again to check if we’re in the right directory: `ls -al`
5. Run the following to pull/update the branch assigned to the site in the Git configuration file: `git pull`
6. Enter your username (LoriWJ) and for the password use your personal access token from GitHub (in 1Password). When it’s done, you’ll see a list of the edited files.
7. If there are any updates to the Craft CMS, plugins or config file, then also [update the site](https://github.com/LorindaH/lorinda/wiki/Update-a-Craft-site).
8. To go back to the root directory, run: `cd ../`

If it says, "Already up to date," use `git status` to check that you're on the branch that you're trying to update. 

[Some more useful commands ›](https://github.com/LorindaH/lorinda/wiki/Useful-Terminal-commands)

## Specify the repo

To specify the repo, in the directory on the remote server that you want to pull to, add an ASCII text file named 'config' to a folder named '.git'. This git configuration file will contain something like the following (change the URL):

```
[core]
    repositoryformatversion = 0
    filemode = true
    bare = false
    logallrefupdates = true
    ignorecase = true
    precomposeunicode = true
[remote "origin"]
    url = https://github.com/WilliamJoseph1/repo.git
    fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
    remote = origin
    merge = refs/heads/master
[pull]
    ff = only
```