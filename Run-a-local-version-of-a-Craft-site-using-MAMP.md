## Step 1: Add Craft files
Your default host for MAMP PRO is “localhost”. The files for localhost are located in the “~/Sites/localhost” folder. The location of the documents (HTML files, PHP files, etc.) of a virtual host is called a document root. 

Create a new Craft site: [https://github.com/LorindaH/lorinda/wiki/Create-a-new-Craft-site](https://github.com/LorindaH/lorinda/wiki/Create-a-new-Craft-site)

## Step 2: Create a localhost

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
If you’re setting up an existing site that has a file called "gulpfile.js", then the stylesheet won’t be set up until you run Gulp (so the front-end won’t look right). If the site has a file called "webpack.config.dev.js" then it uses Webpack instead of Gulp.

Before you use Gulp or Webpack, do the following:  Update the variable `PRIMARY_SITE_URL` in the .env file to your localhost URL, for example, "https://newproject.local". This will be used for the variable "siteProxy".