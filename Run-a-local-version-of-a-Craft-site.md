## Composer

Before you start, make sure you have [Composer](https://docs.google.com/document/d/1ZxSep3daii_cFJyfjjTDwiE1EMl4CnaomBnKz8NYd1U/edit?usp=sharing) installed on the device. You should be running Composer 1.3.0 or later. You can find out your installed version of Composer run the following from your terminal: `composer -v`

If that outputs something lower than 1.3.0, run the following to update your Composer installation: `composer self-update`

## Step 1: Add Craft files
Your default host for MAMP PRO is “localhost”. The files for localhost are located in the “~/Sites/localhost” folder. The location of the documents (HTML files, PHP files, etc.) of a virtual host is called a document root. 

The first step is to create a new document root folder in the folder called “Sites”. If you’re cloning an existing site, you can do this inside the GitHub desktop app. Example new folder: 
Users > lorinda > Sites > newproject

### Create a new site
If it’s a brand new Craft site, run this (replace “newproject” with the project folder name): 
`composer create-project craftcms/craft /Users/lorinda/Sites/newproject`

Composer will take a few minutes to load everything. Once it’s done you’ll see a success message. Next, create a local host so that we have a database as well as a web server to host your Craft project.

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

### Clone an existing site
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

## Step 2: Create a localhost

### DDEV
The best way to create a website locally on our device is to use DDEV. If you haven’t installed it already, set up an account on [Docker Hub](https://hub.docker.com/), download Docker Desktop and install it. Then instal [DDEV-Local](https://ddev.com/get-started/) by doing the following:

1. Open the Terminal.
2. Run this to install Homebrew: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
3. Run the two commands that appear in the Terminal to add Homebrew to your PATH (`echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/lorinda/.zprofile` and `eval "$(/opt/homebrew/bin/brew shellenv)"`).
4. Run this to install DDEV-Local: `brew tap drud/ddev && brew install ddev`

Once you have Docker Desktop up and running, run: `ddev start`

### MAMP PRO
We used to use [MAMP](https://www.mamp.info/) to create a website locally on our device. If you haven’t installed it already, follow [these instructions](https://docs.google.com/document/d/1xAYRNeycmyeVWFy-cj8D4eRD9Oav7fN8eQj5vTcyBSg/edit?usp=sharing).

It’s recommended to create a separate host for each website you create when using MAMP PRO. The first time you add a host, you will see a message telling you that the SSL environment must be set up first. Confirm this dialogue box by clicking the ‘OK’ button. 

To create a new host, do the following: 

1. Select the plus symbol (+) at the bottom left corner of the Hosts table. 
2. Select the Advanced tab then the option for Custom host and select “Continue”. 
3. For the custom name, use something like “newproject.local”.
4. As the document root, select the folder called “web” or “public_html” that’s in your new folder with the Craft files, for example: Users > lorinda > Sites > newproject > web
5. Select the checkbox to add a database.
6. When prompted, grant MySQL privileges, selecting “root” as the user.

## Step 3: Instal Craft
You can test whether you set the local host up correctly by opening “https://newproject.local/admin” or “https://newproject.local/index.php?p=admin” in your web browser (replace “newproject.local” with your web server’s hostname). If you get a 404 error on the admin page, your .htaccess file might be missing from the public folder.

If you’ve done everything right, you should be greeted by Craft’s setup wizard. The alternative way to set up Craft and generate a security key is to run the following in the root directory in Terminal: `php craft setup`

The first step of the installer is to accept the license agreement (scroll down through the agreement and select “Got it”). The second step is to enter your database connection information (if the setup wizard skips this step, it’s because Craft is already able to connect to your database). 

To connect to the database, enter the following:

- Driver (use the default): MySQL
- Server (use the default): 127.0.0.1
- Port (use the default): 3306
- Username: root
- Password: root
- Database name: the one you used when you added the host
- Leave the field for the prefix empty

The third step is to create an admin account. The final step is to define the following:

- System Name: use what’s in the .env file, e.g. $SITE_NAME
- Base URL: use what’s in the .env file, e.g. $PRIMARY_SITE_URL
- Language: en-GB

Select “Finish up” to complete the setup process. A few seconds later, you should have a working Craft install. If it was successful, Craft will redirect you to the control panel, for example: https://newproject.local/admin/dashboard

Once you’ve installed Craft, you may need to go to “Settings” in the Craft control panel and match the variables in there to the ones set in your .env file:

- General (e.g. $SITE_GROUP_NAME).
- Sites: Update the site group name (e.g. $SITE_NAME).
- Email (e.g. $SYSTEM_EMAIL and $EMAIL_SENDER_NAME).

Troubleshooting: 

- When cloning the Help Musicians project, Jonny had to delete his custom module before we could get the Craft installation wizard to appear.
- When setting up a local version of a site, an error message said, "Your project config YAML files are expecting the following plugins to be installed…” But the site works fine after importing the live site’s database (using phpMyAdmin in MAMP).

## Step 4: Import the database and images
If you’re cloning an existing site, you’ll need to import the database and images before the site looks like the live one.
To get the image files, FTP/SFTP/SSH to the live site and copy the assets folder in the public folder (web or public_html).

On some sites, you might not have to import the database, but you'll still need to log in to the Craft control panel and fill in any required fields under “Globals” before the error messages go away. 

To export a live site’s database from the Craft control panel, select “Utilities” in the left sidebar and then “Database Backup”. To import it into your local site, open MAMP, select “MySQL” in the left sidebar then select “phpMyAdmin” and import the database (like you would on a live site).

## Step 5: Compile your stylesheet
If you’re setting up an existing site that has a file called “gulpfile.js”, then the stylesheet won’t be set up until you run Gulp (so the front-end won’t look right). If the site has a file called “webpack.config.dev.js” then it uses Webpack instead of Gulp.

Before you use Gulp or Webpack, do the following: 

1. Make sure Node is installed on the device (you can run `node -v` in the Terminal to check).
2. Update the variable `PRIMARY_SITE_URL` in the .env file to your localhost URL, for example, “https://newproject.local”. This will be used for the variable “siteProxy” in gulpfile.js.