## Instal Local app
To download Local by Flywheel, [visit the website](http://localwp.com/) and select 'Free Download'. Next, choose your platform, and enter some basic information (only the email field is mandatory).

Your download should start right away. Give it a few moments, and then run the installer file. You’ll then be taken to a start-up screen, where you simply need to select 'Let’s Go'. This will install a few programs that are required for Local to work properly. The installation may take a few minutes to complete. If you receive any prompts during the process, make sure to hit 'Yes' to permit the installer to do its job.

After, you’ll be taken straight to your new Local dashboard. Create a free account and select 'Open Local'.

## Add a new website
If you are importing/copying an existing site, see [the next section](#importcopy-a-site). If it’s a brand new site, select 'Add Site' or the plus symbol and choose a name for your site and the folder location. For the environment, the 'Preferred' option works well for most beginner users. Enter the WordPress username and password and make a note of these details. Enter your Mac’s password when prompted.

After a few moments, you’ll see your new site listed in the dashboard. Select 'Trust' next to the SSL entry to trust the certificate and bypass your browser's secure connection warning. You can select the 'Admin' button to log into your site and get to work. You can always come back to this dashboard if you want to make changes to your local site’s setup or domain.

## Import/copy a site
There are two required things that Local needs for the import to be successful:

1. The wp-content folder (containing plugins, themes, and uploads).
2. A database dump as an SQL file.

You can use a plugin like [BackWPup](https://wordpress.org/plugins/backwpup/) to create your export. Create a zip file that contains the wp-content files and an SQL database. To import this zip file, drag and drop it over Local. Local will ask you a few questions about the site, such as the site domain as well as the folder you want to use to hold the site. Depending on the size of the archive, the import can take a few seconds for smaller sites, or much longer if the zip file is quite large.

## Add a file
To add a file to your local installation (like a new theme file), open the local folder path by clicking the arrow next to the file path in the Local dashboard (e.g. /Users/lorindahosseinbucus/Local Sites/starter).

## Check mail
Some actions, like changing the admin email address, require verification via email. Local uses a mail catcher, so every email sent by WordPress inside Local falls into this service. You can access it from the dashboard by clicking on the 'Tools' tab and opening MailHog. In MailHog, you can access the email sent by WordPress and verify the new email address.

## Export your site and make it live
You can use [Local Connect](https://localwp.com/connect/) to move a site between a local environment and the live environment on one of two hosting providers: [Flywheel](http://getflywheel.com/) and [WP Engine](http://wpengine.com/). This streamlines the offline editing and go-live process, and it’s totally free to use. You can create or log into your Flywheel or WP Engine account through the Local dashboard (select the cloud icon in the left sidebar).

In Local, you don’t have access to a control panel with phpMyAdmin to edit the database. In the Local dashboard, you can click on the 'Database' tab and 'Open Adminer' to open the database. In the left sidebar, there are links to import and export a database. Copy the files from the local folder (open this folder by clicking the arrow next to the file path in the Local dashboard).