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