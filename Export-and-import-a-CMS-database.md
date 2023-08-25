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

## Sequel Pro
Download Sequel Pro from https://sequelpro.com/download

Before you get started, make sure that the database file you downloaded is unzipped.

To import a database:
1. [Open Sequel Pro and connect to the database](https://docs.google.com/document/d/1zweAadT-g5bbzPgjdgWQ8YoX8Qg_skrWmQtmQmVYSgY/edit?usp=sharing).
1. Use the drop-down field in the top-left to choose a database to open.
1. Select all the tables in the database.
1. Select the settings (cog icon) at the bottom of the window.
1. Select “Delete Tables”.
1. In the window that opens, enable “Force delete” and then select “Delete”.
1. Select “File” then “Import”.
1. Select the database file that you want to import. It can take a little while to complete.

If when importing a database you get an error message saying the file could not be read in Unicode (UTF-8) then try Western (Mac OS Roman) instead.

