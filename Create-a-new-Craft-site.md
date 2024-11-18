Before you start, make sure you have [Composer](https://docs.google.com/document/d/1ZxSep3daii_cFJyfjjTDwiE1EMl4CnaomBnKz8NYd1U/edit?usp=sharing) installed on the device. You should be running Composer 1.3.0 or later. You can find out your installed version of Composer run the following from your terminal: `composer -v`

If that outputs something lower than 1.3.0, run the following to update your Composer installation: `composer self-update`

## Option 1: Create a fresh site

If it’s a brand new Craft site, and you don't want to copy the boilerplate, create a new document root folder in the folder called "Sites". If you’re cloning an existing site, you can do this inside the GitHub desktop app. Example new folder: Users > lorinda > Sites > newproject

Then run this (replace "newproject" with the project folder name): 
`composer create-project craftcms/craft /Users/lorinda/Sites/newproject`

Composer will take a few minutes to load everything. Once it’s done you’ll see a success message. Next, create a local host so that we have a database as well as a web server to host your Craft project.

## Option 2: Use the boilerplate

To make a copy of the William Joseph boilerplate, do the following:
1. In GitHub, add a new private repo to the WJ organisation (WilliamJosephLtd). Don't add any files, e.g. README.
1. Open the GitHub Desktop app.
1. Clone the boilerplate:
   1. Select ‘Clone Repository’ under the drop-down button labelled ‘Add’.
   1. Select the boilerplate (wj-craft5-boilerplate) from the list of repositories.
   1. In the local path field, create a new folder on your device (e.g. /Users/lorinda/Sites/reponame).
1. Open the project’s root directory in Terminal: 
   1. Open the folder in Visual Studio Code (you can do this from GitHub Desktop). 
   1. Select ‘New Terminal’ from the toolbar in Visual Studio Code (under ‘Terminal’).
1. Create a new branch on the repository by running the following (change the URL for the GitHub repo to the one for the repo you've just set up):
   1. `git init`
   1. `git branch -M main`
   1. `git remote set-url origin https://github.com/WilliamJosephLtd/reponame.git`
   1. `git push -u origin main`
1. Back in GitHub Desktop, add the new repo (Add > Add Existing Repository > Choose).
1. Edit the readme file and package.json to replace the boilerplate details.
1. Follow [the instructions for cloning an existing repo](https://github.com/LorindaH/lorinda/wiki/Clone-an-existing-Craft-site).