## SiteGround
If your hosting account is provided by SiteGround, download and install the SiteGround Migrator plugin on your WordPress website. Once you have activated the plugin, use the token to initiate the transfer from your WP admin. 
In the transfer settings, you can choose whether you want to change the domain (e.g. you’re migrating from a staging site to a live one). If you choose a new domain name, the plugin will transfer a copy of your current database settings and replace the domain information in the migrated database. Your live website will not be affected.

The migration takes a few minutes. A temporary URL is automatically created so you can check your site in the new location (this is valid for 48 hours). If everything looks good, point your domain to your new host server:

* NS1.SITEGROUND.NET 
* NS2.SITEGROUND.NET

## Backup by Migrate
Backup plugin by Migrate: https://wordpress.org/plugins/backup-backup/ 

### Step 1: Backup the source website
1. Instal and activate the Backup plugin by Migrate.
1. Click the email sent to the website’s admin email address.
1. Select ‘Backup Migration’.
1. The free version of the backup plugin used here only works on websites that are smaller than 1 GB. But in the settings on the ‘Create backup(s)’ tab you can exclude items from the backup.
1. Select ‘Create backup’.
1. Copy the URL provided.
### Step 2: Set up the destination website
1. Instal and activate the Backup plugin by Migrate.
1. Click the email sent to the website’s admin email address.
1. Select ‘Backup Migration’.
1. On the destination website, check the box to agree to the terms, then select ‘Set it up’. 
1. Copy the site credentials.
1. In the WordPress admin area, select ‘Backup Migration’.
1. Select ‘Manage & Restore Backup(s)’.
1. Paste the URL to the backup.
