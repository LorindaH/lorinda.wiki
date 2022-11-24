Before you start, make sure you have [Composer](https://docs.google.com/document/d/1ZxSep3daii_cFJyfjjTDwiE1EMl4CnaomBnKz8NYd1U/edit?usp=sharing) installed on the device. You should be running Composer 1.3.0 or later. You can find out your installed version of Composer run the following from your terminal: `composer -v`

If that outputs something lower than 1.3.0, run the following to update your Composer installation: `composer self-update`

## Create a fresh site

If it’s a brand new Craft site, and you don't want to copy the boilerplate, create a new document root folder in the folder called "Sites". If you’re cloning an existing site, you can do this inside the GitHub desktop app. Example new folder: Users > lorinda > Sites > newproject

Then run this (replace "newproject" with the project folder name): 
`composer create-project craftcms/craft /Users/lorinda/Sites/newproject`

Composer will take a few minutes to load everything. Once it’s done you’ll see a success message. Next, create a local host so that we have a database as well as a web server to host your Craft project.

## Use the boilerplate

To make a copy of the William Joseph boilerplate, do the following:
1. In GitHub, add a new private repo to the WJ organisation (WilliamJosephLtd). 
1. Open the GitHub Desktop app.
1. Clone the boilerplate:
   1. Select ‘Clone Repository’ under the drop-down button labelled ‘Add’.
   1. Select the boilerplate (wj-craft4-boilerplate) from the list of repositories.
   1. In the local path field, create a new folder on your device (e.g. /Users/lorinda/Sites/reponame).
1. Open the project’s root directory in Terminal: 
   1. Open the folder in Visual Studio Code (you can do this from GitHub Desktop). 
   1. Select ‘New Terminal’ from the toolbar in Visual Studio Code (under ‘Terminal’).
1. Create a new branch on the repository by running the following (change the URL for the GitHub repo to the one for the repo you've just set up):
   1. `git init`
   1. `git branch -M main`
   1. `git remote set-url origin https://github.com/WilliamJosephLtd/reponame.git`
   1. `git push -u origin main`
1. Back in GitHub Desktop, add the new repo (Add > Add Existing Repository).
1. Edit the readme file and package.json to replace the boilerplate details.
1. Follow the instructions below for cloning an existing repo.

## Clone an existing site
If you’re working on an existing site, clone the repo to your new folder using GitHub desktop. You now have a folder on your device with the Craft files. 

Then do the following:

1. Open the project’s root directory in Terminal by opening the folder in VS Code and selecting the option from the toolbar (Terminal > New Terminal).
2. To install the plugins, run the following in the root directory in Terminal: `composer install`
3. Create the .env file from the .env.example file: `cp .env.example .env`
4. In the .env file, check that the PRIMARY_SITE_URL value is empty before you create a local host and make sure you’re using the dev environment option (`ENVIRONMENT=dev`).

Edit the .env file, adding the following (use quote marks if there is more than one word, i.e. blank space):

- SITE_NAME
- SITE_GROUP_NAME
- SYSTEM_EMAIL
- EMAIL_SENDER_NAME

Each Craft project should have a unique security key, which is shared between each of the environments that the project is installed on. If you already have a key to use, to set the key manually in .env find the following line, paste your security key inside the quotes and save the file (`SECURITY_KEY=""`).

Next, create a local host so that we have a database as well as a web server to host your Craft project.

Troubleshooting: 

- To start again if things aren’t working, delete the folder called “vendor” then run the following in the project’s root directory in the terminal and follow the instructions that appear in the terminal: composer install
- You might need to open the composer.json file and delete lines 2-4 (name, description, type).
- With the Grail site, when I try to run `composer install` I get an error message saying that some of the packages require "ext-imagick", which is missing from my system (it says, "Install or enable PHP's imagick extension"). The checkbox for this extension is already selected in my MAMP settings. I wasn't getting anywhere with the installation so I did what the error message suggested and ignored the extension and ran: `composer install --ignore-platform-req=ext-imagick --ignore-platform-req=ext-imagick`