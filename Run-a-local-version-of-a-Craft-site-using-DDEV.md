The best way to create a website locally on our device is to use DDEV. If you haven't installed it already, set up an account on [Docker Hub](https://hub.docker.com/), download Docker Desktop and install it. Then instal [DDEV-Local](https://ddev.com/get-started/) by doing the following:

1. Open the Terminal.
2. Run this to install Homebrew: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
3. Run the two commands that appear in the Terminal to add Homebrew to your PATH (`echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/lorinda/.zprofile` and `eval "$(/opt/homebrew/bin/brew shellenv)"`).
4. Run this to install DDEV-Local: `brew tap drud/ddev && brew install ddev`

## Step 1: Add Craft files
Create a new Craft site: [https://github.com/LorindaH/lorinda/wiki/Create-a-new-Craft-site](https://github.com/LorindaH/lorinda/wiki/Create-a-new-Craft-site)

## Step 2: Start the project
First, open Docker Desktop.

If the project doesn't already have a folder called "ddev", run: `ddev config`
When you're asked for the docroot path, use the public folder name (e.g. `web` or `public_html`).

To start the project configured in the folder called "ddev", run this: `ddev start`

Update the variable `PRIMARY_SITE_URL` in the .env file to your local URL, for example, "https://newproject.ddev.site".

## Step 3: Import the database
If you're cloning an existing site, you'll need to import the database before the site looks like the live one. 

To export a live site's database from the Craft control panel, select "Utilities" in the left sidebar and then "Database Backup". Download the file and unzip it. To import the database into your local site:

1. Open the root folder in the Terminal and run: `ddev import-db`
1. When prompted, add the file path for the database you downloaded, for example: `/Users/lorinda/Downloads/newproject.sql`

## Step 4: Instal Craft
When you open "https://newproject.ddev.site/admin" in your web browser, you should be greeted by Craft's setup wizard (replace "newproject.ddev.site" with your web server's hostname). If you get a 404 error on the admin page, your .htaccess file might be missing from the public folder.

The first step of the installer is to accept the license agreement (scroll down through the agreement and select "Got it"). The second step is to enter your database connection information (if the setup wizard skips this step, it's because Craft is already able to connect to your database). 

To connect to the database, enter the following:

- Driver (use the default): MySQL
- Server: db
- Port (use the default): 3306
- Username: db
- Password: db
- Database name: db
- Leave the field for the prefix empty

The third step is to create an admin account. The final step is to define the following:

- System Name: use what’s in the .env file, e.g. $SITE_NAME
- Base URL: use what’s in the .env file, e.g. $PRIMARY_SITE_URL
- Language: en-GB

Select "Finish up" to complete the setup process. A few seconds later, you should have a working Craft install. If it was successful, Craft will redirect you to the control panel.

The alternative way to set up Craft and generate a security key is to run the following in the root directory in Terminal: `ddev php craft setup`

## Step 5: Import the images
If you're cloning an existing site, you'll need to import the images before the site looks like the live one. To get the image files, FTP/SFTP/SSH to the live site and copy the assets folder in the public folder (web or public_html).

## Step 6: Compile your stylesheet
If you're setting up an existing site that has a file called "gulpfile.js", then the stylesheet might not be set up until you run Gulp (so the front-end won’t look right). If the site has a file called "webpack.config.dev.js" then it uses Webpack instead of Gulp.

Use Gulp or Webpack: https://github.com/LorindaH/lorinda/wiki/Use-Node,-Gulp-and-Webpack

## Open local database
To open the local database in phpMyAdmin, use port 8036 in the URL, e.g. http://newproject.ddev.site:8036. Note that it doesn't support HTTPS, so use HTTP or you'll get an error about the SSL.

To open the local database in Sequel Pro, run this in the Terminal: `ddev sequelpro`