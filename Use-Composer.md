## Installation

To install Composer on your device globally, run the following in your terminal:
```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === '906a84df04cea2aa72f40b5f787e49f22d4c2f19492ac310e8cba5b96ac8b64115ac402c8cd292b8a03482574915d1a8') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"
```

You want to put the composer.phar into a directory on your PATH, so you can simply call composer from any directory (Global install), using for example: `sudo mv composer.phar /usr/local/bin/composer`

Documentation: https://getcomposer.org/download/ 

## Check the version

Run the following to check which version is being used globally: `composer -V`

To check which version the local site is using, run: `ddev composer`

## Update to Composer 2

If you have any sites on Krystal's hosting servers running Composer 1 and you need or want to upgrade to Composer 2, then run:
`sed -i '/alias composer=\/opt\/krystal\/composer1/d' .bashrc`

Then log out of the terminal and back in again. Composer 2 will now be up and running. Be careful doing this though as there are differences between Composer 1 and 2 (we usually get Joe to update any custom modules first).

## Downgrade locally to Composer 1

If `composer_version: "1"` is specified in the DDEV config file (.ddev > config.yaml), but the local site is using Composer 2, you can errors for things that have been depreciated. 

To get Composer 1 running locally, run `ddev restart` and then `ddev composer install --no-interaction --prefer-dist --optimize-autoloader`.

Then run `ddev composer dump-autoload -a` to regenerate any autoload files. 

## Use it to install the CMS and plugins

Run the following to install the ver­sions of the Craft CMS or plugins in the composer.lock file: `composer install`
