This includes getting the WordPress site to use HTTPS when configuring for SSL.

## Step 1: Change URLs in widgets

The only way I’ve found to change the URLs in the widgets is to go into the widget settings and edit any links and images manually. You could try editing them in the database, but when I tried using an SQL query it just deleted all the text widgets.

## Step 2: Change URLs in plugin settings

Most plugins don’t update the URLs automatically. For example, if you’re using the Elementor plugin for layouts go to: Elementor > Tools > Replace URL

## Step 3: Change URLs in the database

To change all the links and image URLs in posts, etc, do the following:

1. Log in to phpMyAdmin via the control panel (cPanel, Plesk, etc). 
2. Click “Databases”. A list of your databases will appear. Choose the one that is your WordPress database (the database name usually ends with “_wp”). 
3. Click on the “Export” tab and export an SQL version of the database as a backup in case something goes wrong.
4. Look to the top of the screen and you will see several tabs that run across the page. Click on the “SQL” tab to open the SQL editor screen.
5. In the code area, remove anything that’s in there and copy the following SQL queries shown below.
6. Click on the “Go” button to run the code.

The SQL queries to replace the URLs:

```
UPDATE wp_options SET option_value = replace(option_value,'Existing URL','New URL') WHERE option_name = 'home' OR option_name = 'siteurl';
UPDATE wp_posts SET post_content = replace(post_content,'Existing URL','New URL');
UPDATE wp_posts SET guid = replace(guid,'Existing URL','New URL');
UPDATE wp_postmeta SET meta_value = replace(meta_value,'Existing URL','New URL');
UPDATE wp_usermeta SET meta_value = replace(meta_value,'Existing URL','New URL');
UPDATE wp_links SET link_url = replace(link_url,'Existing URL','New URL');
UPDATE wp_links SET link_image = replace(link_image,'Existing URL','New URL');
UPDATE wp_comments SET comment_content = replace(comment_content,'Existing URL','New URL');
```

Be sure to replace “Existing URL” with the old site name and “New URL” with the new site name, for example: `UPDATE wp_posts SET post_content = ( REPLACE( post_content, 'https://testing.domain.co.uk', 'https://domain.co.uk' ) );`
	
Make sure to leave out the forward-slash at the end of both URLs, e.g. “https://domain.co.uk” NOT “https://domain.co.uk/”
	
If using the Yoast SEO plugin also add: 

```
UPDATE wp_yoast_seo_links SET url = replace(url,'Existing URL','New URL');
UPDATE wp_yoast_indexable SET permalink = replace(permalink,'Existing URL','New URL');
```

If using the WooCommerce plugin also add: 

```
UPDATE wp_posts SET post_excerpt = replace(post_excerpt,'Existing URL','New URL');
UPDATE wp_term_taxonomy SET description = replace(description,'Existing URL','New URL');
```
## Step 4: Change URLs in customiser settings

In the WordPress dashboard, there is a section in “Appearance” called “Customise” (or “Customize” if you have the language set to English US). This section is called the customiser, and allows you to edit the theme (e.g. change the favicon). The safest way to edit these is to go to the customiser settings and edit any links and images manually. You could try editing them in the database: most themes save the settings in “wp_options” table under each theme mods, e.g. for Twenty Seventeen, settings are saved in “theme_mods_twentyseventeen”. But they’re time-consuming to set up again if you lose them.

## Step 5: Check the site

To take a look at the site before you point the new domain to it, use the Terminal to change the host file. 

## Step 6: Check links

Once the site is using the new domain name run it through [www.brokenlinkcheck.com](http://www.brokenlinkcheck.com/) to check all the links.

## Troubleshooting

If you’re changing to HTTPS, but still getting a warning message that some elements aren’t secure, in the browser inspect the code and search for “http://” to find where the insecure elements are.

## Just change the WordPress URL

If the site has no content yet, and you just need to change the domain name, you can use one of the following options.

### Option 1: WordPress admin panel

1. Log in to your WordPress control panel.
2. Click “Settings”, and then click “General”.
3. In the “WordPress address (URL)” and “Site address (URL)” fields, enter the new domain name or URL you want to use, and then click “Save Changes”.
4. Change your hosting account's primary hosted domain name to the new domain you want to use.	
5. Return to your site and log in to your WordPress control panel.
6. Click “Settings”, and then click “Permalinks”.
7. Reset your WordPress site's permalinks by clicking “Save Changes”. 

If you can’t access the admin panel, it is still possible to change the URL using one of these techniques:

### Option 2: Edit database
If you know how to access phpMyAdmin on cPanel, then you can edit these values directly:
 
1. Login to phpMyAdmin and click “Databases”. 
2. A list of your databases will appear. Choose the one that is your WordPress database. 
3. All the tables in your database will appear on the screen. From the list, look for wp_options. 
4. Click on the small icon indicated as “Browse”. 
5. A screen will open with a list of the fields within the wp_options table. Under the field option_name, scroll down and look for “siteurl”. 
6. Click the “Edit Field” icon which usually is found at the far left at the beginning of the row. 
7. In the input box for option_value, carefully change the URL information to the new address.
8. Verify this is correct and click “Go” to save the information. You should be returned to your wp_options table. 
9. Look for the “home” field in the table and click “Edit Field”. Note: There are several pages of tables inside wp_options. Look for the arrow symbol to page through them. 
10. In the input box for option_value, carefully change the URL information to the new address. 
11. Verify this is correct and click “Go” to save the information. 

### Option 3: Edit wp-config.php
This is not necessarily the best fix, as it's just hardcoding the values into the site itself. You won't be able to edit them on the general settings page anymore when using this method. Add these two lines to your wp-config.php, where "example.com" is the correct location of your site:
```
define('WP_HOME','http://example.com');
define('WP_SITEURL','http://example.com');
```