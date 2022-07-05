When you’re ready to publish your changes to the site, you deploy them from your remote repository (repo) to your live site (on the remote/hosting server). We usually deploy changes from the GitHub repo.

Before you start, merge the branch you’re working on with the live site’s branch. The live branch will likely be called 'staging' for the staging site and 'master' or 'main' for the live site. You can merge the branch in the GitHub Desktop app or create a pull request in GitHub. 

It’s also a good idea to download a backup of the live database (in case something goes wrong and you need to roll back the changes).

To deploy to a site from a GitHub repo:

1. Open the Termius app and connect to the server using an SSH connection. 
2. Run the following to see the files in the directory: `ls -al`
3. Go to the right directory, i.e. for the staging site, run: `cd staging`
4. Run the following again to check if we’re in the right directory: `ls -al`
5. Run the following to pull the branch assigned to the site: `git pull`
6. Enter your username (LoriWJ) and for the password use your personal access token from GitHub (in 1Password). When it’s done, you’ll see a list of the edited files.
7. If there are any updates to the Craft CMS, plugins or config file, then also update the site.

Other useful commands:

* Go up to the parent folder: `cd ../`
* Stash uncommitted changes on the server: `git stash`
* List files and directories without additional options: `ls`
* List files and directories with additional information like date of creation: `ls -l`
* List files and directories with hidden files: `ls -a`
* List files and directories with additional information and hidden files: `ls -la` or `ls -al`
