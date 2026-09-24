## Workflow steps
We use atomic deployment workflow, which has zero downtime. The workflow steps are loosely described here:
1. Files are pulled from Github.
1. Run gulp build for the frontend assets. 
1. Files are uploaded to the server.
1. Run composer install.
1. Import the .env file for the environment.
1. Symlink the assets folder to a folder elevated above the releases directory. This allows for local Craft asset volume storage to be used across multiple releases.
1. Tell Craft to backup the database, clear caches, run migrations and apply project config.
1. If we get this far without an error, we update the current symlink to the latest release. If anything errors, then the deployment is halted.

The deployment pipeline must be triggered manually by clicking the 'Run Pipeline' button in Buddy. We could trigger it to deploy automatically on a commit to the main branch but we only have 120 executions per month on the free account.

## Edit the server directory 
Before you set up the pipeline, edit the directory on the server (use the file manager in cPanel or an FTP app like Filezilla):
1. In the root directory, add a folder named "prod" for our live site. (We’d name this folder “staging” for a staging site.)
1. Add a folder named "releases" to the "prod" folder.
1. Add a folder named "shared" to the "prod" folder.
1. Add a folder named "deploy-cache" to the "prod" folder.
1. Add a folder named "assets" to the "shared" folder.
1. Add a folder named "backups" to the "shared" folder.
1. Add a folder named "logs" to the "shared" folder.
1. Under "Settings", select "Show Hidden Files (dotfiles)".
1. Add the .env file to the "shared" folder.
1. In the .env file:
   1. Change the environment to "staging".
   1. Add the values for the app ID and security key (copy them from the local site).
   1. Add the staging site's database name, database username, database password, and primary site URL.
1. Add the .htaccess file to the "shared" folder.

After you have run the pipeline:
1. Delete the folder named "public_html".
1. Run this command to create a symlink (short for symbolic link) to the public folder: `ln -s prod/current/web/ public_html`

You have several options when it comes to how to run the symlink command, including the following:
- Connect to the hosting server via SSH using an app like Termius.
- In cPanel, add the command to a new cron job that runs once a minute. Delete the cron job once it has run.

## Set up a new pipeline
To set up a new deployment pipeline:
1. Log in to William Joseph's Buddy account or sign up for a free account on [the Buddy website](https://buddy.works/).
1. We already have a GitHub integration set up with William Joseph's GitHub organisation. But if you're using a new account, set one up under "Integrations" using your GitHub username as the name and your personal access token as the authorisation method.
1. Select "Projects" and "New project".
1. Select the GitHub integration and select the project's GitHub repo from the list.
1. Select "New pipeline" and name it "Deploy to production".
1. In the pipeline settings, select "Manually" as the trigger and the main branch as the branch under code scope (e.g. ‘main’).
1. Select "Add pipeline" to confirm.
1. For the first action, select the Node.js action from the list of actions.
1. Edit the version of Node to match what you're using on the local site (in DDEV).
1. Select the plus sign to add another action and select the Atomic Deployment template. This adds two actions: one to upload the files and one for post-deployment.

In the settings for the Node action, replace the commands with:
```
# Vite
npm ci
npm run build
```

In the upload action, use the default settings except for the following:
1. Select 'Pipeline Filesystem' as the source.
1. Make sure 'Delete files removed in changeset' is enabled.
1. Under 'Ignore files using paths and patterns', add: node_modules/
1. Add the hostname (e.g. name.krystal.uk) and port (722 for Krystal hosting).
1. Add the SSH username in the login field.
1. Select 'Password' as the authentication mode and add the SSH password to the field.
1. For the remote path, select the folder called "deploy-cache" in the "prod" folder, e.g `/home/someorg/prod/deploy-cache`.

In the post-deployment action, use the default settings except change the entry in the SSH commands field to the following:

```
# If we've got this far, we can symlink current to our new release
if [ -d "releases/$BUDDY_EXECUTION_REVISION" ] && [ "$BUDDY_EXECUTION_REFRESH" = "true" ];
then
 echo "Removing: releases/$BUDDY_EXECUTION_REVISION"
 rm -rf releases/$BUDDY_EXECUTION_REVISION;
fi

if [ ! -d "releases/$BUDDY_EXECUTION_REVISION" ];
then
 echo "Creating: releases/$BUDDY_EXECUTION_REVISION"
 cp -dR deploy-cache releases/$BUDDY_EXECUTION_REVISION;
fi

# Go into this release
cd releases/$BUDDY_EXECUTION_REVISION

# Install Composer
echo "Running Composer installation..."
composer install --no-dev --no-progress --no-scripts --no-interaction --prefer-dist --optimize-autoloader --ignore-platform-reqs

# Symlink assets folder to the shared location
# rm .env
ln -s ../../shared/.env .env
cd web
# rm .htaccess
ln -s ../../../shared/.htaccess .htaccess
# assets
rm -rf assets
ln -s ../../../shared/assets assets
cd ..
cd storage
rm -rf backups
ln -s ../../../shared/backups backups
rm -rf logs
ln -s ../../../shared/logs logs
cd ..

# Ensure the craft script is executable
chmod a+x craft

# Backup the database just in case any migrations or Project Config changes have issues
php craft db/backup

# Run pending migrations, sync project config, and clear caches
# php craft clear-caches/all
# php craft migrate/all
# php craft project-config/apply
php craft up

# Go out of releases
cd ../../

# Symlink this release as current
echo "Linking current to revision: $BUDDY_EXECUTION_REVISION"
rm -rf current
ln -s releases/$BUDDY_EXECUTION_REVISION current

# Trim releases beyond last 3
echo "Removing old releases"
cd releases && ls -t | tail -n +4 | xargs rm -rf
```

## Duplicate a pipeline

To set up a deployment pipeline for a staging site:

1. Duplicate the pipeline set up for the production site.
1. In the pipeline settings, change the name to 'Deploy to staging' and the branch to 'staging'.
1. In the settings for the 'Upload files to Krystal' action, change the target path to use the staging site's folder.
1. In the settings for the post-deployment action, change the target path to use the staging site's folder.
1. Run the pipeline to deploy the files.

## Atomic deployment workflow

Learn more about atomic deployment workflow within the context of Craft CMS: 
- From Ryan Irelan: https://craftquest.io/courses/deploying-craft-cms-3/7676
- From Andrew Welch: https://nystudio107.com/blog/executing-atomic-deployments

Or from Buddy: https://buddy.works/blog/introducing-atomic-deployments 