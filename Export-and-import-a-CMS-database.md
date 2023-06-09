## Craft CMS sites
### Craft control panel
If you’re using the Craft CMS, in the Craft control panel under 'Utilities' there is the option to download a backup of the database.

Troubleshooting: On one website, when I imported the database backup that I downloaded from the Craft admin area I got error messages about the SQL syntax but the version I exported from the hosting server using phpMyAdmin (cPanel) was error-free.

### Command-line
This method requires you to have MySQL available on the command line; download the package from http://dev.mysql.com/downloads/shell/ 

To import a database to a Craft site you can run `php craft db/restore` in the Terminal, referencing the database file in the command, for example: `php craft db/restore folder/mydb.sql`

When referencing the database file, the path has to be relative to the directory that you’re running the command from so it’s easier to add the SQL file to the site’s root folder on your device. If you reference a zipped file this command will unzip it but you could also unzip it before running the command.

## phpMyAdmin
This is included in most hosting account control panels (cPanel and Plesk). To open phpMyAdmin in MAMP, select 'MySQL' in the sidebar.

Select the database name from the sidebar then select the 'Import' or 'Export' tab.

When you export an SQL version of the database from phpMyAdmin, select 'Custom - display all possible options' and make sure the checkbox next to 'Add DROP TABLE / VIEW / PROCEDURE / FUNCTION / EVENT / TRIGGER statement' is selected (this means any current data is replaced when you import it).

To open the local database in phpMyAdmin if you're using DDEV, use port 8036 in the URL, for example: `http://newproject.ddev.site:8036/`. Note that it doesn't support HTTPS, so use HTTP or you'll get an error about the SSL.

## Sequel Pro
Download Sequel Pro from https://sequelpro.com/download  

Once you’ve installed the Sequel Pro app, select the plus symbol at the bottom of the app window and add the database using the host details.
To import a database select 'File' then 'Import'.

To open the local database in Sequel Pro if you're using DDEV, run this in the Terminal: `ddev sequelpro`

If when importing a database you get an error message saying the file could not be read in Unicode (UTF-8) then try Western (Mac OS Roman) instead.

