## Craft CMS control panel
If you’re using the Craft CMS, in the Craft control panel under 'Utilities' there is the option to download a backup of the database.

Troubleshooting: On one website, when I imported the database backup that I downloaded from the Craft admin area I got error messages about the SQL syntax but the version I exported from the hosting server using phpMyAdmin (cPanel) was error-free.

## phpMyAdmin
This is included in most hosting account control panels (cPanel and Plesk). To open phpMyAdmin in MAMP, select 'MySQL' in the sidebar.

Select the database name from the sidebar then select the 'Import' or 'Export' tab.

When you export an SQL version of the database from phpMyAdmin, select 'Custom - display all possible options' and make sure the checkbox next to 'Add DROP TABLE / VIEW / PROCEDURE / FUNCTION / EVENT / TRIGGER statement' is selected (this means any current data is replaced when you import it).

If you get a 500 internal server error as the subprocess (php) failed to send content during the allowed timeframe, the database is probably too large; use the command-line instead.

## Command-line

When referencing the database file, the path has to be relative to the directory that you’re running the command from so it’s easier to add the SQL file to the folder where you are running the command. 

To import a database to a Craft CMS you can run `php craft db/restore` in the Terminal, referencing the database file in the command, for example: `php craft db/restore folder/mydb.sql`

If you reference a zipped file this command will unzip it but you could also unzip it before running the command. This method requires you to have MySQL available on the command line (download the package from [dev.mysql.com](http://dev.mysql.com/downloads/shell/)).

You can also run something like this if you're using Krystal hosting: `mysql -u krystald_myuser -p krystald_mydata < mydumpfile.sql`

Connect to the server using SSH and then run your command (I use Termius). When you hit return, you’ll be prompted to enter the password for the database user. Enter it and press return again to start the import (it’ll take a while to do this).

To import the database in this way, you need to have the following information:
- The location and filename of your database dump file (this often has a .sql extension, and you can upload it to your home directory using FTP). It has to be extracted (not compressed, e.g. a zip file). 
- The name of the database you want to import into (the database must already exist, so create it if you haven’t already done so).
- A valid database username (and password) with full permissions to the database.

Here's a breakdown of the command: 
- `mysql`: This is the command used to run MySQL in interactive mode.
- `-u krystald_myuser`: This is the MySQL user you configured in cPanel beforehand.
- `-p`: This tells MySQL that you will enter a password manually.
- `krystald_mydata`: This is the full name of the database you want to import into.
- `<`: this is the redirection symbol; here, it’s saying to take what’s on the right and send it to what’s on the left.
- `mydumpfile.sql`: This is the MySQL backup/dump file you want to import. In this example, the file is in the current working directory, so it does not need to be preceded by a path. If your dump file is located in a different folder, either change to that folder and run the command from there or include the full path to the dump file.

## Sequel Pro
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

## Lando
To import a database when using Lando to run a local site, you can run “lando db-import” in the Terminal, referencing the database file in the command, for example: `lando db-import mydb.sql.gz`

## DDEV
To export the default local database when using DDEV, run `ddev export-db -f project-name.sql.gz`, replacing `project-name` with your DDEV project name.

To import the database into your local site:

1. Open the root folder in the Terminal and run: `ddev import-db`
1. When prompted, add the file path for the database you downloaded, for example: `/Users/lorinda/Downloads/newproject.sql`
