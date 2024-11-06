You’d need to follow these steps when:

- someone else is working on the site and you’ve pulled Git commits from the repo; or
- you’re deploying Git commits to a remote/hosting server.

Run `craft up` (or `ddev craft up` if it's on your local site) to run pending migrations and apply project config changes. Alternatively, see the details below.

## Update the Craft CMS or plugins

If there are any updates to the Craft CMS or plugins run the following commands in the Terminal:

1. To clear all the Craft caches (asset caches, asset indexing data, asset transform index, compiled classes, compiled templates, and control panel resources), run `php craft clear-caches/all` or `ddev php craft clear-caches/all` if it's on your local site.
1. To install the ver­sions of the Craft CMS or plugins in the composer.lock file, run `composer install` or `ddev composer install` if it's on your local site.
1. To apply all new migrations (migrations are PHP classes that make one-time changes to the system), run `php craft migrate/all` or `ddev php craft migrate/all` if it's on your local site. You can also run this if you've imported a database from a website on an older version of Craft CMS.

## Update the project config

If there are any updates to the config file, you’ll see a notification in the Craft control panel that says, “Your project config YAML files contain pending changes.” You could click the button in the notification (labelled “Review”) and follow the instructions in the control panel but you’ll be given several options. It’s easier to run `php craft project-config/apply` or `ddev php craft project-config/apply` if it's on your local site.

## Update the CSS or JS files

If you’ve made changes to the CSS or JS files run the Gulp or Webpack task to update the files called main.css and main.js.