You’d need to follow these steps when:

- someone else is working on the site and you’ve pulled Git commits from the repo; or
- you’re deploying Git commits to a remote/hosting server.

## Update the Craft CMS or plugins

If there are any updates to the Craft CMS or plugins run the following commands in the Terminal:

1. Run the following to install the ver­sions of the Craft CMS or plugins in the composer.lock file: `composer install`
2. Run the following to apply all new migrations (migrations are PHP classes that make one-time changes to the system): `php craft migrate/all`

## Update the project config

If there are any updates to the config file, you’ll see a notification in the Craft control panel that says, “Your project config YAML files contain pending changes.” You could click the button in the notification (labelled “Review”) and follow the instructions in the control panel but you’ll be given several options to choose from. It’s easier to run the following in the Terminal: `php craft project-config/apply`

## Update the CSS or JS files

If you’ve made changes to the CSS or JS files run the Gulp or Webpack task to update the files called main.css and main.js.