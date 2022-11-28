If you’re working on an existing site, [clone the repo](https://github.com/LorindaH/lorinda/wiki/Create-a-new-Craft-site) to your new folder using GitHub desktop. You now have a folder on your device with the Craft files. 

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