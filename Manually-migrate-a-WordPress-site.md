## Get files from the current provider
If you’re manually migrating from a site you don’t have access to, ask for the following:

* A zip file with the site’s wp-content folder.
* The contents of the htaccess file (file found in the root folder, but it’s sometimes a hidden file).
* Check if any of the other files outside of the wp-content folder have been edited.
* A backup of the database. 
* If it’s available, provide the uploads folder path set in the media settings (Settings > Media).
* Check if anything else is set up on the server, e.g. email addresses.

Source website = original website you want to move to a new account.

Destination website = new website you want to move the files to.

I have never managed to successfully manually migrate a whole site, so we are only going transfer some of the web files.

## Step 1: Download website files
1. Log in to the control panel (cPanel or Plesk) for the source website and click on “File Manager”.
1. Open public_html folder, select the wp-content folder, then click “Compress”. (In Plesk to zip the files select “Add to archive”.)
1. In the “Compress” window choose “Zip Archive” then click “Compress File(s)”. A new zip archive will be created in the folder. 
1. Select the compressed file and click “Download”.

## Step 2: Download database
1. While still in the control panel (cPanel or Plesk) for the source website, open phpMyAdmin. 
1. Select the database and click the “Export” tab.
1. Select “Custom - display all possible options”.
1. Make sure the checkbox next to “Add DROP TABLE / VIEW / PROCEDURE / FUNCTION / EVENT / TRIGGER statement” is selected. This will drop (delete) the table if it exists and recreate it in the database you are importing it to.
1. Select “Go” to download an SQL database.

## Step 3: Upload website files
1. Log in to the control panel (cPanel or Plesk) for the destination website.
1. Check the mail exchanger settings (this is to make sure the site can send email notifications).
1. Instal WordPress if it hasn’t already been installed.
1. Select “File Manager”.
1. Open the public_html folder. Download a backup of the wp-content folder then delete it (you hopefully won’t need to use this backup though).
1. Within the public_html folder, click “Upload” and upload the backup zip file.
1. Right-click on the uploaded zip file and select “Extract”.

## Step 4: Upload database content
1. While still in the control panel (cPanel or Plesk) for the destination website, open phpMyAdmin, select the new database and export a backup of it.
1. Click on “Import”, select the backup database file and click “Go”.
1. If the destination site isn’t a fresh WordPress installation, you may need to delete any extra tables that the original database had installed but aren’t used anymore (select “drop”).

## Other steps
### Change media path
The uploads folder path option has been depreciated so you won’t see the field on newer installs of WordPress. Before you migrate the database, log in to WordPress and copy the uploads folder path in the media settings (Settings > Media).
Check the media path on the new site:

1. Log in to WordPress on the destination website.
1. Go to: Settings > Media
1. In the field labelled ‘Store uploads in this folder’ check that the path is correct. It should be something like: /wp-content/uploads
1. If the path doesn’t match the one you copied before the migration, update it and click “Save Changes”.

### Rename database tables
Sometimes, web developers or hosting providers change the database table prefix. To change the settings of your migrated site, do the following:

1. On the root of your site, locate the file called “wp-config.php” and open it. 
1. Look for this line: $table_prefix = 'wp_';
1. Change this line to reflect your table prefix (don’t forget the underscore at the end of the prefix). For example, if your table prefix was “test_” you would change the line of code to this: $table_prefix = 'test_';
1. Save the file.

### Add the .htaccess file
If you can’t see the inner pages, this might be because there is a problem with the .htaccess file. If the .htaccess file is missing from the root folder, or if the full stop is missing from the filename, when you visit an inner page, you see an error message that says, “Not Found. The requested document was not found on this server. Web Server at [domain name].” This is the server 404 page (plain white page), not the WordPress 404 page (which is styled like the rest of the site).

It’s best to copy the .htaccess file from the old server. Alternatively, you can get the default WordPress content from here: https://wordpress.org/support/article/htaccess/

## Troubleshooting
### Blank screen (no more memory)
If you visit the site and just get a blank white screen, your site might have run out of memory. To increase the PHP memory, add the following to the bottom of the .htaccess file: `php_value memory_limit 256M`

Be careful because increasing the memory limit can sometimes make inefficiencies in WordPress harder to detect. Before increasing the memory limit in WordPress, try to uncover what is sucking up so much memory. Throwing more resources at a problem may cost a lot more in the long run, especially if you have to upgrade hosting plans. 

One component of WordPress that is prone to issues if overlooked, is the version of PHP your hosting server is using. Not only does this compromise security, but the latest version, PHP 7.3, can handle as many as three as many requests per second as PHP 5.6. So updating to the latest version of PHP on your hosting server will make WordPress more efficient and negate the need to increase the memory limit in WordPress.

### SSL error
There’s no way to install a free Let’s Encrypt or AutoSSL certificate on a site before it uses the domain name. So you’ll just need to select the option in your browser to proceed anyway.

### Permission denied
When I tried to visit an image file on one site that I’d migrated, I got redirected to a page with an error message that says, “Forbidden – You don’t have permission to access this file.” In the log in Plesk, there are a lot of errors logged that say, “Permission denied.”

The permissions seem to be incorrect on wp-content and its contained directories and files, which is causing the issues. It depends on the setup of the server that it came from. The current permissions are: The owner can do everything and no one else can even read it. If the files are owned by the webservers user that will work, but in our setup, there are multiple users that require access to them.

Run the following via the command line in the httpdocs folder to change the permissions:

`find . -type f -print0 | xargs -0 chmod 0644`

`find . -type d -print0 | xargs -0 chmod 0755`

### Requested document not found
When I tried to visit an inner page or image file on a site that I’d migrated, I got a page with an error message that says, “Not Found – The requested document was not found on this server.” This was because the .htaccess file was missing.