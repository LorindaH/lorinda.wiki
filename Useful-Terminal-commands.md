## Use the Terminal
To open it on a Mac, open the Launchpad and search for "Terminal".

I use Termius to access the Terminal on remote/hosting servers via SSH. 

I also use it in VSCode like this:
1. Open the project’s root directory folder in VS Code.
1. Select the option in the toolbar to open the Terminal (Terminal > New Terminal).

## Files
* Go to a directory/folder (replace `<folder>` with your folder name): `cd <folder>`
* Go up to the parent folder: `cd ../`
* List files and directories without additional options: `ls`
* List files and directories with additional information like date of creation: `ls -l`
* List files and directories with hidden files: `ls -a`
* List files and directories with additional information and hidden files: `ls -la` or `ls -al`
* Duplicate a file (replace `<old>` with your existing file name and `<new>` with the name of the file you are creating): `cp <old> <new>`
* See the contents of a file (replace `<file name>` with your file name, e.g. `cat .env`): `cat <file name>`

To edit a file: 
* Open the file using the nano command (replace `<file name>` with your file name, e.g. `nano .env`): `nano <file name>`
* Make your desired changes. Note that you can use the arrow keys to move around in the file.
* Press the "CTRL" and "X" keys to close the file. 
* You will be prompted to save your changes; press the "y" key to save your changes and then press enter to exit.

## Git
* Stash uncommitted changes: `git stash`
* Pull/update the branch: `git pull`
* Only update the branch if it can be fast-forwarded without creating new commits: `git pull --ff-only`
* See what branch you are currently on: `git status`
* Move to a different branch (replace `<branch>` with your branch name): `git checkout <branch>`

## Craft
* Apply all new migrations: `php craft migrate/all`
* Apply the changes in the project config YAML files: `php craft project-config/apply`
* Set up Craft and generate a security key: `php craft setup`

## Composer
* Install the dependencies listed in the composer file (plugins, etc): `composer install`
* Check which version of Composer is installed: `composer -v`

## Node
* Check which version of Node is installed (you could also use “node --version”): `node -v`
* Verify which version of NVM (Node Version Manager) is installed: `command -v nvm`
* Install the latest release of Node: `nvm install node`
* Install a specific version of Node (replace `<version>` with the version number): `nvm install <version>`
* Install Node 12.13.0: `nvm install 12.13.0`
* Download, compile and install the Node version specified in a .nvmrc file: `nvm install`
* Use the version of Node specified in a .nvmrc file: `nvm use`

## NPM (Node Package Manager)
* Install the Node packages listed as dependencies in the package.json file using NPM (Node Package Manager): `npm install`
* Install the Gulp CLI globally: `npm install --global gulp-cli`
* Install Gulp globally: `npm i --global gulp`

## Gulp
* Check if you have the Gulp CLI (Command Line Interface) installed: `gulp -v`
* Run the Gulp task: `gulp`

## Webpack
* Watch your asset files in a proxy server: `npm start` or `npm run watch`
* Build the assets for production (so that they can be committed to Git): `npm run build`
